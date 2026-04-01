# 接口审计报告

## 1. 审计入口
- 审计函数：`api.authentication.resetPassword`
- 路由/URL：`PUT /ghost/api/admin/authentication/password_reset`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:287`
- 认证要求：公开接口，无后台认证

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求体 | `password_reset[0].token` | JSON Body | base64 编码 reset token | 是 | 会先 decodeBase64 再解析 |
| 请求体 | `password_reset[0].oldPassword` | JSON Body | 字符串 | 是 | 最终传入 `models.User.changePassword` |
| 请求体 | `password_reset[0].newPassword` | JSON Body | 字符串 | 是 | 与 `ne2Password` 做一致性校验 |
| 请求体 | `password_reset[0].ne2Password` | JSON Body | 字符串 | 是 | 必须匹配 `newPassword` |
| 请求参数 | `ip` | Frame options / req.ip | IP | 间接受控 | 用于重置 userLogin brute-force 计数 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):287 注册为 `PUT /ghost/api/admin/authentication/password_reset`。
2. 路由中间件只有 `shared.middleware.brute.globalBlock`，没有与 token 或邮箱绑定的专门限速。
3. 输入校验位于 [ghost/core/core/server/api/endpoints/utils/validators/input/password_reset.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/validators/input/password_reset.js):13 的 `resetPassword()`：
   - 仅校验 `newPassword === ne2Password`
4. 业务入口在 [ghost/core/core/server/api/endpoints/authentication.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/authentication.js):147 的 `resetPassword`：
   - `auth.setup.assertSetupCompleted(true)()`
   - `auth.passwordreset.extractTokenParts(frame)`
   - `auth.passwordreset.protectBruteForce(params)`
   - `auth.passwordreset.doReset(internalOptions, tokenParts, api.settings)`
   - `web.shared.middleware.api.spamPrevention.userLogin().reset(frame.options.ip, \`${tokenParts.email}login\`)`
5. `extractTokenParts()` 在 [ghost/core/core/server/services/auth/passwordreset.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/passwordreset.js):61：
   - 对 `token` 进行 `decodeBase64`
   - 用 `security.tokens.resetToken.extract` 提取 tokenParts
   - token 无法解析时抛错
6. `protectBruteForce()` 在同文件第 79 行：
   - 使用进程内对象 `tokenSecurity[email+expires]`
   - 当某 token 组合计数达到 10 时阻断
   - 但从当前片段看不到计数递增逻辑，需继续验证是否在其他位置维护
7. `doReset()` 在同文件第 90 行：
   - 读取 `db_hash`
   - `models.User.getByEmail(tokenParts.email)`
   - `security.tokens.resetToken.compare({token, dbHash, password})`
   - 校验 token 是否过期/已失效
   - 调用 `models.User.changePassword({oldPassword,newPassword,user_id:user.id})`
   - 保存用户状态为 `active`
   - 生成 `emailVerificationToken`
8. 敏感操作点：
   - 通过公开接口直接执行后台用户密码修改
   - 依赖 reset token 作为主要授权凭据
   - 可能产生可区分的 token 状态错误信息

## 4. 漏洞列表

### 漏洞 1: token 暴力尝试防护可疑，保护逻辑可能未生效
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  `protectBruteForce()` 试图通过 `tokenSecurity[email+expires]` 阻断重复尝试，但在当前静态分析范围内没有看到该计数器的递增逻辑。如果该对象从未更新，那么该防护形同虚设，接口实际只有路径/IP 级 `globalBlock`。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/authentication/password_reset`
  -> `auth.passwordreset.extractTokenParts`
  -> `auth.passwordreset.protectBruteForce`
  -> 检查 `tokenSecurity[...]?.count >= 10`
  -> 当前未见计数维护
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/authentication/password_reset HTTP/1.1
Host: target
Content-Type: application/json

{
  "password_reset": [{
    "token": "BASE64_RESET_TOKEN",
    "oldPassword": "wrong-old-password",
    "newPassword": "NewPassw0rd!",
    "ne2Password": "NewPassw0rd!"
  }]
}
```
- 漏洞利用脚本或命令行：
```bash
for i in $(seq 1 20); do
  curl -s 'https://target/ghost/api/admin/authentication/password_reset' \
    -X PUT \
    -H 'Content-Type: application/json' \
    -d '{"password_reset":[{"token":"BASE64_RESET_TOKEN","oldPassword":"wrong","newPassword":"NewPassw0rd!","ne2Password":"NewPassw0rd!"}]}' >/dev/null &
done
wait
```
- 影响：
  若保护逻辑未生效，攻击者可对已获得的 reset token 进行更高频率的错误尝试、状态探测或配合其他业务条件做重放测试。
- 利用前提：
  需要有效或可解析的 reset token。
- 现有防护：
  `globalBlock`、token 比对、密码一致性校验。
- 绕过/失败原因分析：
  如果运行时其他模块确实维护了 `tokenSecurity` 计数，则该问题不成立；需要运行态验证。

### 漏洞 2: 可区分的 token 错误信息可能泄露密码重置状态
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  `extractTokenParts()` 和 `doReset()` 对不同失败原因抛出不同错误：
  - `corruptedToken`
  - `expired`
  - `invalidToken`
  这些差异若在响应中可见，可帮助攻击者判断 token 是否格式正确、是否过期、是否已被使用。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/authentication/password_reset`
  -> `extractTokenParts()`
  -> `doReset()`
  -> 根据 token 解析/比对原因产生不同异常
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/authentication/password_reset HTTP/1.1
Host: target
Content-Type: application/json

{
  "password_reset": [{
    "token": "MALFORMED_OR_EXPIRED_TOKEN",
    "oldPassword": "x",
    "newPassword": "NewPassw0rd!",
    "ne2Password": "NewPassw0rd!"
  }]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/authentication/password_reset' \
  -X PUT \
  -H 'Content-Type: application/json' \
  -d '{"password_reset":[{"token":"MALFORMED","oldPassword":"x","newPassword":"NewPassw0rd!","ne2Password":"NewPassw0rd!"}]}'
```
- 影响：
  提供 token 生命周期与状态探测能力，通常用于辅助更深层攻击，而非单独构成高危漏洞。
- 利用前提：
  需要能观察接口错误细节。
- 现有防护：
  需要看 API 错误处理中是否统一模糊化。
- 绕过/失败原因分析：
  若上层统一只返回通用错误文本，则该问题影响较小。

## 5. 待验证点
- `tokenSecurity` 的计数是否在其他模块被更新。
- `oldPassword` 在 reset token 场景下是否必须正确，还是只作为兼容字段。
- 不同 token 失败原因在实际 HTTP 响应中是否可区分。

## 6. 结论
该接口的核心授权仍依赖 reset token，本轮未发现明确的公开认证绕过。但 token 暴力尝试防护逻辑是否真正生效存在疑点，且错误分支可能暴露 token 状态，建议继续运行态验证。
