# 接口审计报告

## 1. 审计入口
- 审计函数：`api.users.read`
- 路由/URL：`GET /ghost/api/admin/users/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L94)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | 用户主键，支持 `me` |
| 查询参数 | `include` | `req.query.include` | string | 是 | `count.posts/permissions/roles/roles.permissions` |
| 查询参数 | `filter` | `req.query.filter` | string | 是 | 用户过滤 |
| 查询参数 | `fields` | `req.query.fields` | CSV/string | 是 | 返回列筛选 |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 允许 `GET` |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L94) 注册为 `GET /ghost/api/admin/users/:id`。
2. `tokenPermissionCheck` 允许 integration token 对 `users` 发起 `GET`。
3. 控制器 [users.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/users.js#L102) 允许 `data: ['id','slug','email','role']`，因此按 id 路由最终进入 `models.User.findOne(frame.data, frame.options)`。
4. serializer 使用 [mappers/users.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/mappers/users.js#L4)，`password` 虽被移除，但其他资料字段和 include 的角色/权限仍可返回。

## 4. 漏洞列表

### 漏洞 1: integration token 可按用户 ID 读取单个后台用户完整资料
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口允许 integration token 按用户 ID 读取后台用户详情，并可附带角色、权限等关系。它与列表接口一起构成完整用户枚举面。
- 漏洞触发数据流：
  `GET /ghost/api/admin/users/:id`
  -> `mw.authAdminApi`
  -> `tokenPermissionCheck(allow users GET)`
  -> `api.users.read`
  -> `models.User.findOne`
  -> `mappers/users`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/users/6645f31c9c8d3a0012345678?include=roles,permissions HTTP/1.1
Host: target
Authorization: Ghost <valid-integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <valid-integration-token>' \
  'https://target/ghost/api/admin/users/6645f31c9c8d3a0012345678?include=roles,permissions'
```
- 影响：
  精准暴露单个后台账户的邮箱、资料、角色和权限。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  后台鉴权；`password` 字段脱敏。
- 修复建议：
  将用户详情读取从 integration token 默认能力中移除，或至少减少返回字段。

## 5. 待验证点
- 需要确认 `id=me` 是否对 integration token 有特殊行为；静态代码显示 `permissionOnlySelf` 只用于 token 接口，不用于普通 read。

## 6. 结论
这是一个明确的用户资料暴露面，主要问题仍是 integration token 读取范围过宽。
