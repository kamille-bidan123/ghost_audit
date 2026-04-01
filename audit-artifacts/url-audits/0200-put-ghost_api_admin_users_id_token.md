# 接口审计报告

## 1. 审计入口
- 审计函数：`api.users.regenerateToken`
- 路由/URL：`PUT /ghost/api/admin/users/:id/token`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L103)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | 支持 `me` |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L103) 注册为 `PUT /ghost/api/admin/users/:id/token`。
2. 控制器 [users.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/users.js#L241) 同样使用 `permissionOnlySelf(frame)`，只允许更新自己的 token。
3. `query(frame)`：
   - `fetchOrCreatePersonalToken(targetId)` 若无 token 先创建
   - 然后调用 `models.ApiKey.refreshSecret(model.toJSON(), {id:model.id})`
4. `ApiKey.refreshSecret()` 会生成新的 secret 并写回数据库，见 [api-key.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/api-key.js#L50)。
5. 输出序列化 [users output](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/users.js#L42) 仍会直接返回新的完整 `apiKey` 对象。

## 4. 漏洞列表

### 漏洞 1: token 轮换接口直接返回新的长期 secret
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  一旦管理员浏览器环境被 XSS 或恶意扩展污染，`PUT /users/me/token` 会成为高价值的长期凭证重置与导出接口，攻击者不仅能拿到 secret，还能主动轮换，造成用户侧排障困难和持久化控制。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/users/me/token`
  -> `permissionOnlySelf`
  -> `fetchOrCreatePersonalToken`
  -> `ApiKey.refreshSecret`
  -> `frame.response.apiKey.secret`
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/users/me/token HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -X PUT \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  'https://target/ghost/api/admin/users/me/token' | jq '.apiKey.secret'
```
- 影响：
  攻击者可以刷新并导出新的长期后台 token。
- 利用前提：
  需要受害者已登录后台，且浏览器上下文已被污染。
- 现有防护：
  `permissionOnlySelf`。
- 修复建议：
  轮换后只显示一次短生命周期明文，或要求额外密码/二次验证确认。

### 漏洞 2: 若原本不存在 token，轮换接口同样会隐式创建新 token
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `regenerateToken` 并不要求 token 已存在，而是先 `fetchOrCreatePersonalToken`。这意味着“轮换”语义实际上也兼具“创建”能力，扩大了凭证生成面。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/users/me/token`
  -> `fetchOrCreatePersonalToken`
  -> 无 token 时 `ApiKey.add`
  -> `ApiKey.refreshSecret`
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/users/me/token HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s -X PUT \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  'https://target/ghost/api/admin/users/me/token'
```
- 影响：
  进一步增加站点长期管理凭证数量。
- 利用前提：
  需要有效后台会话。
- 现有防护：
  `permissionOnlySelf`。
- 修复建议：
  将“首次生成”和“轮换”拆分为不同接口和显式用户动作。

## 5. 待验证点
- 需要确认该 token 是否有默认过期策略；从当前模型看更像长期 secret。

## 6. 结论
这个接口是一个高价值凭证管理面，核心问题在于能直接生成/轮换并返回完整长期 secret。
