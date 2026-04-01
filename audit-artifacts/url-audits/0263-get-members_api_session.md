# 接口审计报告

## 1. 审计入口
- 审计函数：`middleware.getIdentityToken`
- 路由/URL：`GET /members/api/session`
- 文件位置：
  - [ghost/core/core/server/web/members/app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):68
  - [ghost/core/core/server/services/members/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/middleware.js):149
  - [ghost/core/core/server/services/members/members-ssr.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-ssr.js):314
- 认证要求：成员 session

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 成员 session | cookie | request cookies | cookie | 是 | 决定输出哪个 identity token |
| 会话派生信息 | transient_id | session/cookies | string | 否 | 参与 token 派生 |

## 3. 数据流分析

1. 路由调用 `getIdentityToken()`。
2. 中间件调用 `membersService.ssr.getIdentityTokenForMemberFromSession(req, res)`。
3. 若 session 有效，则返回一个 identity token 纯文本。
4. 若 session 无效或无法派生 token，SSR 层可能先删除 session，再在路由层返回 `204`。
5. 该 token 后续被 `/members/api/create-stripe-update-session`、`/members/api/member/offers`、`/members/api/member/email` 等接口使用。

## 4. 漏洞列表

### 漏洞 1: 接口直接把高价值 identity token 暴露给前端，是 members billing 链路的关键敏感读面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  identity token 可直接驱动多个成员账单和资料相关接口。该接口返回纯文本 token，任何同源 XSS、恶意脚本或受污染前端依赖都可先调此接口，再调用 billing/member 写接口。
- 漏洞触发数据流：
  session cookie -> `getIdentityTokenForMemberFromSession()` -> plain text identity token -> 其他 body-token 接口。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/session HTTP/1.1
  Cookie: ghost-members-ssr=...
  ```
- 漏洞利用脚本或命令行：
  ```bash
  TOKEN=$(curl -s 'https://target/members/api/session' \
    -H 'Cookie: ghost-members-ssr=SESSION_COOKIE')
  curl -s 'https://target/members/api/member/offers' \
    -H 'Content-Type: application/json' \
    --data "{\"identity\":\"$TOKEN\"}"
  ```
- 影响：
  一旦浏览器内存在脚本执行能力，攻击者可以轻易把 cookie session 转换为可跨接口复用的 bearer token。
- 利用前提：
  需要成员 session。
- 现有防护：
  无 session 时不返回 token。
- 绕过/失败原因分析：
  风险不在鉴权缺失，而在 token 暴露给前端本身。

### 漏洞 2: 返回值是纯文本 bearer token，容易进入日志、调试面板和错误上报链路
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  与 cookie 不同，纯文本响应更容易被 fetch 拦截器、浏览器 devtools、前端埋点、反向代理日志或异常采集系统记录。
- 漏洞触发数据流：
  `GET /members/api/session` -> plain text response body -> frontend/logging pipeline。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/session
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i 'https://target/members/api/session' \
    -H 'Cookie: ghost-members-ssr=SESSION_COOKIE'
  ```

### 漏洞 3: 登录态与失效态响应差异明显，可被同源脚本用作成员状态探针
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  有效 session 返回 `200 + token`，无效时返回 `204`。这能让前端脚本快速判断当前浏览器是否持有活跃 members session。
- 漏洞触发数据流：
  session state -> `getIdentityToken()` -> 200/204 响应差异。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/session
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i 'https://target/members/api/session'
  ```

## 5. 待验证点
- 需要确认 identity token 默认有效期和作用域。
- 需要继续核查前端是否把该 token 缓存在内存之外的位置。

## 6. 结论
`GET /members/api/session` 是 members 体系里的关键敏感接口，因为它把 session 兑换成了可直接驱动 billing/member 写面的 bearer token。若前端有 XSS 或供应链污染，该接口会显著放大后果。
