# 接口审计报告

## 1. 审计入口
- 审计函数：`api.users.readToken`
- 路由/URL：`GET /ghost/api/admin/users/:id/token`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L98)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | 支持 `me` |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L98) 注册为 `GET /ghost/api/admin/users/:id/token`。
2. 控制器 [users.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/users.js#L223) 使用自定义权限 `permissionOnlySelf(frame)`，只允许读取自己的 token。
3. `query(frame)` 通过 `fetchOrCreatePersonalToken(targetId)` 查找或创建 `type='admin'` 的个人 API key，见 [users.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/users.js#L29)。
4. 输出序列化 [users output](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/users.js#L35) 直接返回 `apiKey: model.toJSON(frame.options)`。
5. `ApiKey` 模型没有对 `secret` 做输出脱敏，默认会把 `secret` 连同 `id/type/user_id/role_id` 一起返回，见 [api-key.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/api-key.js#L1)。

## 4. 漏洞列表

### 漏洞 1: 读取接口会在首次访问时自动创建个人 admin token
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `GET /users/:id/token` 不只是读取现有 token，还会在不存在时自动创建一个新的个人 admin token。这意味着单纯的“查看 token”动作本身就会扩大凭证面，并为后续泄露创造条件。
- 漏洞触发数据流：
  `GET /ghost/api/admin/users/me/token`
  -> `permissionOnlySelf`
  -> `fetchOrCreatePersonalToken(userId)`
  -> 若无 token 则 `models.ApiKey.add({user_id, type:'admin'})`
  -> `frame.response.apiKey = model.toJSON()`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/users/me/token HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  'https://target/ghost/api/admin/users/me/token'
```
- 影响：
  会增加站点存在的长期管理凭证数量，扩大凭证泄露面。
- 利用前提：
  需要有效后台会话且只能读自己的 token。
- 现有防护：
  `permissionOnlySelf`。
- 修复建议：
  将“读取 token”和“首次生成 token”分离为两个明确动作。

### 漏洞 2: 直接返回个人 admin token secret
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口会把个人 `ApiKey` 的 `secret` 原样返回给前端。如果管理员浏览器环境被 XSS、恶意扩展或调试代理污染，这个接口就是直接的长期凭证导出点。
- 漏洞触发数据流：
  `GET /ghost/api/admin/users/me/token`
  -> `fetchOrCreatePersonalToken`
  -> `model.toJSON()`
  -> `frame.response.apiKey.secret`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/users/me/token HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  'https://target/ghost/api/admin/users/me/token' | jq '.apiKey.secret'
```
- 影响：
  一旦浏览器上下文被拿下，攻击者可获取可复用的后台 token。
- 利用前提：
  需要受害者已登录后台，且浏览器环境已被污染。
- 现有防护：
  `permissionOnlySelf`。
- 修复建议：
  仅在显式生成/轮换时返回一次 secret，读取场景只返回存在性或指纹。

## 5. 待验证点
- 需要运行态确认 staff token 是否也可通过 session 场景调用 `id=me`。

## 6. 结论
这个接口最关键的问题不是越权，而是把“读取 token”设计成了“必要时创建并返回完整长期凭证”。
