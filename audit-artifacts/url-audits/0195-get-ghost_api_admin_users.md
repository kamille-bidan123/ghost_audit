# 接口审计报告

## 1. 审计入口
- 审计函数：`api.users.browse`
- 路由/URL：`GET /ghost/api/admin/users`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L93)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 允许 `GET /users` |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 查询参数 | `include` | `req.query.include` | string | 是 | `count.posts/permissions/roles/roles.permissions` |
| 查询参数 | `filter` | `req.query.filter` | string | 是 | 用户过滤 |
| 查询参数 | `fields` | `req.query.fields` | CSV/string | 是 | 返回列筛选 |
| 查询参数 | `limit` | `req.query.limit` | number/string | 是 | 分页大小 |
| 查询参数 | `order` | `req.query.order` | string | 是 | 排序 |
| 查询参数 | `page` | `req.query.page` | number | 是 | 分页 |
| 查询参数 | `debug` | `req.query.debug` | boolean | 是 | 调试输出 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L93) 注册为 `GET /ghost/api/admin/users`。
2. `tokenPermissionCheck` 明确允许 integration token 调用 `users: ['GET']`，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js#L55)。
3. 控制器 [users.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/users.js#L76) 允许 `include/filter/fields/limit/order/page/debug`。
4. `browse.query(frame)` 直接调用 `models.User.findPage(frame.options)`。
5. `ALLOWED_INCLUDES` 允许请求 `permissions`、`roles` 和 `roles.permissions`，见 [users.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/users.js#L10)。
6. 用户序列化使用 [mappers/users.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/mappers/users.js#L4)，最终返回用户资料 JSON；`User.toJSON()` 会删除 `password`，但不会删除 `email`、通知偏好等其他字段，见 [user.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/user.js#L284)。

## 4. 漏洞列表

### 漏洞 1: integration token 可批量读取用户资料、邮箱和权限结构
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `GET /users` 对 integration token 开放，而且允许 `include=roles,permissions,roles.permissions`。这意味着泄露的 integration token 可以批量枚举后台用户的邮箱、角色、权限结构以及其他个人资料字段。`password` 虽被去除，但高价值身份情报仍然完整保留。
- 漏洞触发数据流：
  `GET /ghost/api/admin/users`
  -> `mw.authAdminApi`
  -> `tokenPermissionCheck(allow users GET)`
  -> `api.users.browse`
  -> `models.User.findPage`
  -> `mappers/users`
  -> 返回用户资料/邮箱/角色/权限
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/users?include=roles,permissions,roles.permissions HTTP/1.1
Host: target
Authorization: Ghost <valid-integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <valid-integration-token>' \
  'https://target/ghost/api/admin/users?include=roles,permissions,roles.permissions'
```
- 影响：
  可枚举后台账户邮箱、角色和权限，显著提升后续钓鱼、密码攻击和横向移动成功率。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  后台鉴权；`password` 字段脱敏。
- 修复建议：
  收缩 integration token 对用户资料读取的范围，至少不应默认暴露邮箱和权限明细。

## 5. 待验证点
- 需要运行态确认具体返回字段是否包含额外通知设置、最后登录时间等敏感元数据。

## 6. 结论
这个接口的核心风险是最小权限不足：integration token 可以批量拿到完整的后台用户画像和权限结构。
