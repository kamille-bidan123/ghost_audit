# 接口审计报告

## 1. 审计入口
- 审计函数：`membersService.api.middleware.sendMagicLink` -> `RouterController.sendMagicLink`
- 路由/URL：`POST /members/api/send-magic-link`
- 文件位置：[app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js#L80)
- 认证要求：匿名可访问，受 integrity token 与多层限速保护

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Body | `email` | JSON Body | string/email | 是 | 目标邮箱 |
| Body | `emailType` | JSON Body | string | 是 | `signin/signup/subscribe` |
| Body | `includeOTC` | JSON Body | bool/string | 是 | sign-in 时可请求 OTC |
| Body | `honeypot` | JSON Body | string | 是 | 反机器人字段 |
| Body | `labels` | JSON Body | array | 是 | signup/subscribe 时写入 tokenData |
| Body | `name` | JSON Body | string | 是 | signup/subscribe 时写入 tokenData |
| Body | `newsletters` | JSON Body | array | 是 | signup/subscribe 时校验 |
| Body | `urlHistory` | JSON Body | array | 是 | 归因信息 |
| Body | `integrityToken` | JSON Body | string | 是 | 请求完整性 token |
| Header | `Referer` / redirect | Header/query | URL | 是 | 进入 referrer |
| 网络层 | `req.ip` | 连接信息 | IP | 条件可控 | 限速键与 tokenData |

## 3. 数据流分析
1. 路由在 [app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js#L80) 注册为 `POST /members/api/send-magic-link`。
2. 入口中间件链包括：
   - `bodyParser.json()`
   - `verifyIntegrityToken`
   - `membersAuthEnumeration`
   - `membersAuth`
3. `verifyIntegrityToken` 位于 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/middleware.js#L171)，是否强制阻断取决于配置 `verifyRequestIntegrity`。
4. 控制器 [router-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/controllers/router-controller.js#L693)：
   - 校验 email、emailType
   - 规范化 email
   - honeypot 命中时伪装成功
   - `signup/subscribe` 走 `_handleSignup`
   - `signin` 走 `_handleSignin`
5. `_handleSignin()` 在 [router-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/controllers/router-controller.js#L879)：
   - 先按 email 查 member
   - member 不存在时返回不同错误文案
   - 然后 `_sendEmailWithMagicLink(..., includeOTC)`
6. 成功返回体可能包含：
   - `inboxLinks`
   - `otc_ref`
7. 该接口是 members 身份建立的核心入口，后续 `verifyOTC` 和 `createSessionFromMagicLink` 都围绕它生成的 token/otc 流转。

## 4. 漏洞列表

### 漏洞 1: 邮箱存在性仍可能通过响应差异被枚举
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  虽然接口前置了 `membersAuthEnumeration` 和 `membersAuth` 限速，但 `_handleSignin()` 在 member 不存在时会抛出不同错误消息，而成功路径会返回 `201` 且可能带 `inboxLinks`/`otc_ref`。如果限速被分布式绕过，仍可能形成邮箱存在性枚举面。
- 漏洞触发数据流：
  `POST /members/api/send-magic-link`
  -> `membersAuthEnumeration` / `membersAuth`
  -> `RouterController.sendMagicLink`
  -> `_handleSignin`
  -> `memberRepository.get({email})`
  -> 存在/不存在分支
- 漏洞触发 URL 参数构造：
```http
POST /members/api/send-magic-link HTTP/1.1
Host: target
Content-Type: application/json

{
  "email": "victim@example.com",
  "emailType": "signin",
  "integrityToken": "<token>"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/members/api/send-magic-link' \
  -X POST \
  -H 'Content-Type: application/json' \
  --data '{"email":"victim@example.com","emailType":"signin","integrityToken":"<token>"}'
```
- 影响：
  可用于探测某邮箱是否是 members 用户。
- 利用前提：
  需要绕过或分散限速，并能拿到 integrity token。
- 现有防护：
  integrity token；两层专用限速；honeypot。
- 修复建议：
  对 signin 请求统一返回成功样式响应，把是否存在 member 的差异完全吸收进邮件链或异步侧。

### 漏洞 2: OTC 模式返回 `otc_ref`，形成额外可攻击凭证面
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  当 `includeOTC` 为真时，成功响应会返回 `otc_ref`。这不是直接高危问题，但它把后续 OTC 验证所需的一半材料公开给前端，使得攻击面从“仅邮件 token”扩展成“公开 ref + 6 位码”组合。
- 漏洞触发数据流：
  `POST /members/api/send-magic-link`
  -> `sendMagicLink`
  -> `_handleSignin(... includeOTC=true)`
  -> `_sendEmailWithMagicLink`
  -> 响应返回 `otc_ref`
- 漏洞触发 URL 参数构造：
```http
POST /members/api/send-magic-link HTTP/1.1
Host: target
Content-Type: application/json

{
  "email": "victim@example.com",
  "emailType": "signin",
  "includeOTC": true,
  "integrityToken": "<token>"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/members/api/send-magic-link' \
  -X POST \
  -H 'Content-Type: application/json' \
  --data '{"email":"victim@example.com","emailType":"signin","includeOTC":true,"integrityToken":"<token>"}'
```
- 影响：
  为后续 `verify-otc` 暴力尝试提供公开引用标识。
- 利用前提：
  需要先对目标邮箱触发 OTC 登录流程。
- 现有防护：
  OTC 专用限速；integrity token。
- 修复建议：
  限制 OTC 启用范围，并确保 `otc_ref` 生命周期极短。

## 5. 待验证点
- 需要运行态确认 `verifyRequestIntegrity` 默认是否开启；若关闭，integrity token 只记录日志不阻断。

## 6. 结论
这个接口的主要风险不是单点绕过，而是“枚举防护依赖限速”和“OTC 模式扩展了前端可见凭证面”。
