# 接口审计报告

## 1. 审计入口
- 审计函数：`api.users.read`
- 路由/URL：`GET /ghost/api/admin/users/email/:email`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L97)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `email` | `req.params.email` | string/email | 是 | 目标邮箱 |
| 查询参数 | `include` | `req.query.include` | string | 是 | 允许角色/权限 include |
| 查询参数 | `filter` | `req.query.filter` | string | 是 | 用户过滤 |
| 查询参数 | `fields` | `req.query.fields` | CSV/string | 是 | 返回列筛选 |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 允许 `GET` |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L97) 注册为 `GET /ghost/api/admin/users/email/:email`，注释明确指出“不在 public api 暴露邮箱”，但这里仍在 admin api 内部暴露。
2. 控制器复用 `api.users.read`，而 `read` 的 `data` 包含 `email`，见 [users.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/users.js#L102)。
3. `tokenPermissionCheck` 允许 integration token 对 `users` 发起 `GET`，因此该按邮箱检索接口也对 integration token 开放。
4. 最终调用 `models.User.findOne({email})` 并返回用户完整资料 JSON。

## 4. 漏洞列表

### 漏洞 1: integration token 可按邮箱精确枚举后台用户
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口等价于一个高精度后台邮箱探针。任何泄露的 integration token 都可以对任意邮箱发起查询，并根据 `200`/`404` 或返回内容判断该邮箱是否为后台用户，同时拿到对应角色和资料。
- 漏洞触发数据流：
  `GET /ghost/api/admin/users/email/:email`
  -> `mw.authAdminApi`
  -> `tokenPermissionCheck(allow users GET)`
  -> `api.users.read`
  -> `models.User.findOne({email})`
  -> 返回用户资料或 `NotFound`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/users/email/admin@example.com HTTP/1.1
Host: target
Authorization: Ghost <valid-integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H 'Authorization: Ghost <valid-integration-token>' \
  'https://target/ghost/api/admin/users/email/admin@example.com'
```
- 影响：
  可精确识别后台管理员邮箱并获取资料，显著降低社工和账号攻击成本。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  后台鉴权。
- 修复建议：
  立即将按邮箱读取用户的接口从 integration token 访问面移除，必要时仅允许 self/admin session 使用。

## 5. 待验证点
- 需要运行态确认返回码和错误体是否稳定可区分存在/不存在用户。

## 6. 结论
这是这批接口里最明确的邮箱枚举面之一，而且对 integration token 开放，风险高于普通 `GET /users/:id`。
