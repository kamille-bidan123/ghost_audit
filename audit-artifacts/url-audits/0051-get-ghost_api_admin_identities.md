# 接口审计报告

## 1. 审计入口
- 审计函数：`api.identities.read`
- 路由/URL：`GET /ghost/api/admin/identities`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:279`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理鉴权链 | `Ghost <jwt>` | 是 | token 或 session |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 请求头 | `Origin`/`Referrer` | session 来源绑定 | URL | 是 | 间接受控 |

## 3. 数据流分析
1. 路由定义于 `routes.js:279`：`router.get('/identities', mw.authAdminApi, http(api.identities.read))`。
2. `mw.authAdminApi` 对 integration token 不放行，因为 allowlist 中没有 `identities`。
3. endpoint 见 `ghost/core/core/server/api/endpoints/identities.js`：
   - 尝试 `frame.user.load(['roles'])`
   - 取第一个角色名
   - 调用 `IdentityTokenService.instance.getTokenForUser(frame.user.get('email'), role)`
   - 返回 `{token}`
4. `IdentityTokenServiceWrapper` 使用 `ghost_private_key` 初始化签名器，见 `identity-token-service-wrapper.js`。
5. `IdentityTokenService.getTokenForUser()` 会签发一个 5 分钟有效的 RS256 JWT，claim 包含：
   - `sub = email`
   - 可选 `role`
   - `issuer = admin URL`
6. 这是一个“把后台用户身份重新签发为 identity token”的接口，风险核心在于谁有权获取、token 可被哪些下游系统接受。

## 4. 漏洞列表

### 漏洞 1: 接口直接签发用户身份 token，若 staff token 可访问则存在高价值横向滥用面
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  该接口本身不接收外部业务参数，但它会基于当前后台用户邮箱与角色直接签发一个新的 identity token。若任何可自动化使用的后台 token 或较低权限 staff 身份都能访问，该接口会成为“从一个后台能力切换到另一个身份域”的桥梁。
- 漏洞触发数据流：
  `GET /ghost/api/admin/identities` -> `mw.authAdminApi` -> `api.identities.read` -> `IdentityTokenService.instance.getTokenForUser(email, role)` -> 返回签名 token
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/identities HTTP/1.1
Host: target
Authorization: Ghost <staff-token-or-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <staff-token>' \
  https://target/ghost/api/admin/identities
```
- 影响：
  可生成新的身份令牌，被下游身份系统接受时可能扩大滥用半径。
- 利用前提：
  需要有效后台身份；integration token 默认应无法访问。
- 现有防护：
  `mw.authAdminApi` 与 endpoint `permissions: true`。
- 绕过/失败原因分析：
  风险是否成立取决于该 identity token 的消费面和 staff token 权限边界。

## 5. 待验证点
- 哪些前端/服务端组件接受该 identity token。
- staff token 是否允许访问该接口。
- 返回 token 是否受额外 audience 约束。

## 6. 结论
该接口不是输入污染点，但属于高价值身份桥接点，建议重点验证它的授权边界和 token 消费面。
