# 接口审计报告

## 1. 审计入口
- 审计函数：`api.users.read`
- 路由/URL：`GET /ghost/api/admin/users/slug/:slug`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L95)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `slug` | `req.params.slug` | string | 是 | 用户 slug |
| 查询参数 | `include` | `req.query.include` | string | 是 | 允许角色/权限 include |
| 查询参数 | `filter` | `req.query.filter` | string | 是 | 用户过滤 |
| 查询参数 | `fields` | `req.query.fields` | CSV/string | 是 | 返回列筛选 |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 允许 `GET` |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L95) 注册为 `GET /ghost/api/admin/users/slug/:slug`。
2. 控制器复用 `api.users.read`，而 `read.data` 支持按 `slug` 查找，见 [users.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/users.js#L102)。
3. `tokenPermissionCheck` 允许 integration token 访问该接口。
4. 最终 `models.User.findOne({slug})` 返回命中的用户，并由 [mappers/users.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/mappers/users.js#L4) 序列化为完整用户资料。

## 4. 漏洞列表

### 漏洞 1: integration token 可按 slug 精准检索后台用户资料
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  除了按 id 和 email，系统还允许按 slug 检索后台用户。slug 往往更接近公开作者标识，因此攻击者可以从公开站点拿到作者 slug 后，利用 integration token 直接映射到后台用户资料与角色信息。
- 漏洞触发数据流：
  `GET /ghost/api/admin/users/slug/:slug`
  -> `mw.authAdminApi`
  -> `tokenPermissionCheck(allow users GET)`
  -> `api.users.read`
  -> `models.User.findOne({slug})`
  -> 返回用户资料
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/users/slug/jane-doe HTTP/1.1
Host: target
Authorization: Ghost <valid-integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <valid-integration-token>' \
  'https://target/ghost/api/admin/users/slug/jane-doe'
```
- 影响：
  允许把公开作者 slug 精确映射到后台账户资料，增强情报收集能力。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  后台鉴权；`password` 脱敏。
- 修复建议：
  若无强需求，不应向 integration token 暴露按 slug 的后台用户读取能力。

## 5. 待验证点
- 需要确认公开作者 slug 与后台 user slug 是否始终一致；如果一致，这个接口的情报价值会更高。

## 6. 结论
这个接口进一步放大了用户资料暴露面，尤其方便把公开站点作者身份映射到后台账户。
