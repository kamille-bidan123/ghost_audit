# 接口审计报告

## 1. 审计入口
- 审计函数：`routerController.createCheckoutSetupSession`
- 路由/URL：`POST /members/api/create-stripe-update-session`
- 文件位置：
  - [ghost/core/core/server/web/members/app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):97
  - [ghost/core/core/server/services/members/members-api/controllers/router-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/controllers/router-controller.js):137
- 认证要求：请求体中的 `identity` token

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求体 | `identity` | JSON body | string | 是 | 成员身份 token |
| 请求体 | `subscription_id` | JSON body | string | 是 | 可选，指定某个订阅 |
| 请求体 | `successUrl` | JSON body | URL string | 是 | Stripe 完成后跳转地址 |
| 请求体 | `cancelUrl` | JSON body | URL string | 是 | Stripe 取消后跳转地址 |
| 成员状态 | stripe subscriptions | member repository | relation | 否 | 用于决定 customer/currency |

## 3. 数据流分析

1. 路由未挂 `bodyParser`，依赖上层 members-api 中间件链解析 body。
2. 控制器读取 `req.body.identity`，调用 `_tokenService.decodeToken(identity)` 解析成员邮箱。
3. 通过 `_memberRepository.get({email})` 获取 member，再拉取 `stripeSubscriptions`。
4. 若传入 `subscription_id`，则在当前 member 的订阅列表中查找匹配项；否则使用 member 级 customer。
5. 直接把 `successUrl`、`cancelUrl`、`subscription_id`、`currency` 传给 `_stripeAPIService.createCheckoutSetupSession(...)`。
6. 最终返回 `{sessionId, publicKey}`，供前端跳转到 Stripe Checkout。

## 4. 漏洞列表

### 漏洞 1: `successUrl/cancelUrl` 直接透传到 Stripe，会形成开放跳转和钓鱼链路拼接点
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口没有在控制器侧校验 `successUrl` 和 `cancelUrl` 是否属于站点同源或可信域名，而是直接传给 Stripe 会话创建逻辑。若下游服务未强制约束，攻击者可构造恶意返回地址，把用户从可信支付流导向攻击者控制页面。
- 漏洞触发数据流：
  `req.body.successUrl/cancelUrl` -> `createCheckoutSetupSession()` -> `_stripeAPIService.createCheckoutSetupSession()` -> Stripe redirect。
- 漏洞触发 URL 参数构造：
  ```http
  POST /members/api/create-stripe-update-session HTTP/1.1
  Host: target
  Content-Type: application/json

  {
    "identity": "MEMBER_IDENTITY",
    "successUrl": "https://evil.example/stripe-success",
    "cancelUrl": "https://evil.example/stripe-cancel"
  }
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/members/api/create-stripe-update-session' \
    -H 'Content-Type: application/json' \
    --data '{"identity":"MEMBER_IDENTITY","successUrl":"https://evil.example/stripe-success","cancelUrl":"https://evil.example/stripe-cancel"}'
  ```
- 影响：
  支付更新流程可被拼接成可信外观的跳转链，放大钓鱼、会话诱导和支付社工风险。
- 利用前提：
  需要有效成员 identity token。
- 现有防护：
  仅校验 identity 对应的 member 存在，且 `subscription_id` 必须属于该成员。
- 绕过/失败原因分析：
  对跳转地址没有显式 allowlist，因此风险取决于 Stripe service 层是否另行拦截。

### 漏洞 2: `identity` 是请求体 bearer 凭证，泄露后可被直接用于创建高价值 billing 会话
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口不依赖当前 cookie session，而是接受 body 中的 `identity`。如果前端脚本、日志、代理、浏览器扩展或 XSS 泄露该 token，攻击者可直接为受害成员创建 Stripe 更新会话。
- 漏洞触发数据流：
  `identity` -> `_tokenService.decodeToken()` -> `_memberRepository.get({email})` -> Stripe setup session -> 返回 `sessionId`。
- 漏洞触发 URL 参数构造：
  ```http
  POST /members/api/create-stripe-update-session HTTP/1.1
  Content-Type: application/json

  {"identity":"STOLEN_IDENTITY"}
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i 'https://target/members/api/create-stripe-update-session' \
    -H 'Content-Type: application/json' \
    --data '{"identity":"STOLEN_IDENTITY"}'
  ```
- 影响：
  可推动用户进入账单更新流程，进一步组合社工页面或探测订阅状态。
- 利用前提：
  需要获得 identity token。
- 现有防护：
  token 需要能成功解码并映射到真实 member。
- 绕过/失败原因分析：
  该模式本质上是 bearer token；一旦 token 外泄，无需会话 cookie。

### 漏洞 3: 可被反复调用创建 Stripe setup session，存在外部依赖放大型 DoS 面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口每次请求都会查 member、拉订阅、命中 Stripe API 创建 session，没有看到速率限制、幂等键或挑战验证。对单个被盗 identity 重放请求，会把本地数据库查询和第三方 Stripe 调用都拉高。
- 漏洞触发数据流：
  高频 `POST` -> member lookup -> subscriptions fetch -> Stripe create session。
- 漏洞触发 URL 参数构造：
  ```http
  POST /members/api/create-stripe-update-session
  {"identity":"MEMBER_IDENTITY"}
  ```
- 漏洞利用脚本或命令行：
  ```bash
  seq 1 200 | xargs -I{} -P 20 curl -s 'https://target/members/api/create-stripe-update-session' \
    -H 'Content-Type: application/json' \
    --data '{"identity":"MEMBER_IDENTITY"}' >/dev/null
  ```
- 影响：
  增加 Stripe API 配额消耗、应用线程占用和账单链路抖动。
- 利用前提：
  需要有效 identity。
- 现有防护：
  未在该路由上看到显式 brute-force 或 rate limit。
- 绕过/失败原因分析：
  风险集中在“高价值外部 API 调用可被低成本重复触发”。

## 5. 待验证点
- 需要继续检查 `_stripeAPIService.createCheckoutSetupSession()` 是否对 `successUrl/cancelUrl` 做了同源限制。
- 需要验证 identity token 的有效期和撤销机制。

## 6. 结论
该接口属于高价值 billing 写面。最关键的问题是跳转 URL 直传和 body bearer token 模式，一旦前端或日志泄露 identity，攻击者就能批量触发 Stripe 更新会话。
