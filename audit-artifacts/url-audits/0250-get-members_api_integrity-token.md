# 接口审计报告

## 1. 审计入口
- 审计函数：`middleware.createIntegrityToken`
- 路由/URL：`GET /members/api/integrity-token`
- 文件位置：
  - [ghost/core/core/server/web/members/app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):71
  - [ghost/core/core/server/services/members/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/middleware.js):160
- 认证要求：无

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求上下文 | 无显式参数 | HTTP request | none | 否 | 任意客户端可调用 |
| 服务端状态 | theme secret | requestIntegrityTokenProvider | secret | 否 | 用于签名 token |

## 3. 数据流分析

1. 路由没有认证、没有 rate limit。
2. `createIntegrityToken` 直接调用 `membersService.requestIntegrityTokenProvider.create()`。
3. provider 生成 `expiry:nonce:hmac` 形式的 token，并直接写回响应体。
4. 该 token 主要供 `/members/api/send-magic-link`、`/members/api/verify-otc` 等请求体携带。
5. `verifyIntegrityToken` 只校验 HMAC 和过期时间，没有服务端一次性消费状态。

## 4. 漏洞列表

### 漏洞 1: token 可匿名批量领取且无重放跟踪，完整性机制容易退化为可复用门票
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口公开发放 integrity token，token 仅依赖 HMAC 和过期时间，没有服务端存储、单次使用或绑定客户端上下文。攻击者可以先批量领取，再在有效期内重复使用。
- 漏洞触发数据流：
  匿名 `GET /integrity-token` -> stateless token -> 作为 `integrityToken` 提交到后续 members 写接口。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/integrity-token HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  TOKEN=$(curl -s 'https://target/members/api/integrity-token')
  curl -s 'https://target/members/api/send-magic-link' \
    -H 'Content-Type: application/json' \
    --data "{\"email\":\"victim@example.com\",\"integrityToken\":\"$TOKEN\"}"
  ```
- 影响：
  若系统将其视为主要请求完整性防护，会被匿名预取和重放削弱。
- 利用前提：
  接口可达。
- 现有防护：
  token 有过期时间和 HMAC。
- 绕过/失败原因分析：
  没有服务端 replay 检测，无法阻止同一 token 被多次消费。

### 漏洞 2: 缺少速率限制，可能成为后续认证链路的低成本前置放大器
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  如果 send-magic-link/verify-otc 等接口依赖 integrity token 作为前置门票，那么匿名、无限制获取 token 的端点会降低该机制的真实阻拦能力。
- 漏洞触发数据流：
  高频 `GET /integrity-token` -> 大量有效 token -> 批量驱动后续认证请求。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/integrity-token
  ```
- 漏洞利用脚本或命令行：
  ```bash
  seq 1 200 | xargs -I{} -P 30 curl -s 'https://target/members/api/integrity-token' >/dev/null
  ```
- 影响：
  会稀释完整性 token 的防刷价值，并增加成员认证接口的攻击吞吐。

### 漏洞 3: 若 `verifyRequestIntegrity` 配置关闭，该 token 机制会退化为安全外观而非实际控制
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `verifyIntegrityToken` 在 `verifyRequestIntegrity=false` 时会对缺失或无效 token 只记录告警并继续放行。这意味着部署方可能误以为自己启用了完整性校验，实际却没有强制执行。
- 漏洞触发数据流：
  `integrity-token` -> 下游写接口 -> `verifyIntegrityToken()` -> 配置关闭时继续 `next()`。
- 漏洞触发 URL 参数构造：
  ```http
  POST /members/api/send-magic-link
  {"email":"victim@example.com"}
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i 'https://target/members/api/send-magic-link' \
    -H 'Content-Type: application/json' \
    --data '{"email":"victim@example.com"}'
  ```
- 影响：
  形成“看似有 token，实际上不强制”的配置陷阱。

## 5. 待验证点
- 需要确认 request integrity token 的默认过期时间。
- 需要验证生产默认 `verifyRequestIntegrity` 是否开启。

## 6. 结论
`GET /members/api/integrity-token` 本身不是越权点，但它是 members 认证链路的重要基建。匿名可批量领取、无 replay 防护和可配置为非强制，是这条链路的主要薄弱点。
