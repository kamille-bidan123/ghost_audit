# 接口审计报告

## 1. 审计入口
- 审计函数：`membersService.api.middleware.verifyOTC` -> `RouterController.verifyOTC`
- 路由/URL：`POST /members/api/verify-otc`
- 文件位置：[app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js#L93)
- 认证要求：匿名可访问，受 integrity token 与 OTC 专用限速保护

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Body | `otc` | JSON Body | string | 是 | 一次性验证码 |
| Body | `otcRef` | JSON Body | string | 是 | OTC 引用 |
| Body | `integrityToken` | JSON Body | string | 是 | 请求完整性 token |
| Header | `Referer` / redirect | Header/query | URL | 是 | 参与 redirectUrl 构造 |
| 网络层 | `req.ip` | 连接信息 | IP | 条件可控 | OTC 限速键 |

## 3. 数据流分析
1. 路由在 [app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js#L93) 注册为 `POST /members/api/verify-otc`。
2. 中间件链包括：
   - `bodyParser.json()`
   - `verifyIntegrityToken`
   - `otcVerificationEnumeration`
   - `otcVerification`
3. 控制器 [router-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/controllers/router-controller.js#L778)：
   - 要求 `otc` 和 `otcRef`
   - 用 `tokenProvider.getTokenByRef(otcRef)` 找回原始 token
   - 调用 `tokenProvider.verifyOTC(otcRef, otc)` 验证 HOTP
   - 成功后生成 `timestamp:hash` 形式的 `otcVerificationHash`
   - 再用 `magicLinkService.getSigninURL(tokenValue, 'signin', referrer, otcVerificationHash)` 返回 `redirectUrl`
4. OTC 底层实现 [single-use-token-provider.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/single-use-token-provider.js#L165)：
   - 通过 `uuid -> token` 查找
   - 用 `deriveCounter(otcRef, tokenValue)` 生成 HOTP counter
   - `hotp.verify(...)`
5. 该接口本身不直接建立 session，而是把通过验证后的结果包装进 redirectUrl，供后续 magic link session 交换使用。

## 4. 漏洞列表

### 漏洞 1: OTC 验证属于“公开 ref + 短码”模式，重放与爆破压力集中在限速
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  `verify-otc` 只需要两项材料：公开返回给前端的 `otcRef` 和短验证码 `otc`。其安全性主要依赖 HOTP 正确性与 `otcVerification*` 限速。如果限速可被分布式绕过、代理 IP 污染或完整性 token 不是强制阻断，这条链就会变成可持续试探的短码验证面。
- 漏洞触发数据流：
  `POST /members/api/verify-otc`
  -> `verifyIntegrityToken`
  -> `otcVerificationEnumeration` / `otcVerification`
  -> `RouterController.verifyOTC`
  -> `getTokenByRef(otcRef)`
  -> `verifyOTC(otcRef, otc)`
  -> 成功则返回 `redirectUrl`
- 漏洞触发 URL 参数构造：
```http
POST /members/api/verify-otc HTTP/1.1
Host: target
Content-Type: application/json

{
  "otcRef": "<public-otc-ref>",
  "otc": "123456",
  "integrityToken": "<token>"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/members/api/verify-otc' \
  -X POST \
  -H 'Content-Type: application/json' \
  --data '{"otcRef":"<public-otc-ref>","otc":"123456","integrityToken":"<token>"}'
```
- 影响：
  一旦限速失效，可尝试对 OTC 做在线爆破，拿到登录 redirectUrl。
- 利用前提：
  需要先获得有效 `otcRef`。
- 现有防护：
  integrity token；两层 OTC 限速；HOTP 校验。
- 修复建议：
  保持 integrity token 强制开启，并为 `otcRef` 加入更短有效期和使用次数约束。

### 漏洞 2: 成功后直接返回可消费的 `redirectUrl`
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  OTC 验证成功后，接口不返回“已验证”状态，而是直接返回后续可用的 `redirectUrl`。这降低了后续利用链复杂度，一旦 OTC 被撞中或被窃取，攻击者立即获得可消费链接。
- 漏洞触发数据流：
  `POST /members/api/verify-otc`
  -> `verifyOTC`
  -> `_createHashFromOTCAndToken`
  -> `magicLinkService.getSigninURL(...)`
  -> `res.json({redirectUrl})`
- 漏洞触发 URL 参数构造：
```http
POST /members/api/verify-otc HTTP/1.1
Host: target
Content-Type: application/json

{
  "otcRef": "<public-otc-ref>",
  "otc": "<valid-otc>",
  "integrityToken": "<token>"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/members/api/verify-otc' \
  -X POST \
  -H 'Content-Type: application/json' \
  --data '{"otcRef":"<public-otc-ref>","otc":"<valid-otc>","integrityToken":"<token>"}'
```
- 影响：
  成功验证后的下一步利用几乎零成本。
- 利用前提：
  需要有效 OTC。
- 现有防护：
  HOTP 校验和限速。
- 修复建议：
  可考虑把 redirectUrl 绑定到当前浏览器上下文，或只返回一次性 server-side challenge。

## 5. 待验证点
- 需要确认 `otcVerificationHash` 的 5 分钟窗口是否严格校验且不可重放。

## 6. 结论
该接口的核心安全性高度依赖限速、完整性 token 和 `otcRef` 生命周期；成功后直接返回 `redirectUrl` 也压缩了攻击链。
