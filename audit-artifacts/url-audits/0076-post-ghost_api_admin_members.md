# 接口审计报告

## 1. 审计入口
- 审计函数：`api.members.add`
- 路由/URL：`POST /ghost/api/admin/members`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):122
  - [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):91
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求体 | `members[0].email` | JSON body | email | 是 | 必填 |
| 请求体 | `members[0].name` 等 | JSON body | mixed | 是 | 其余 member 字段 |
| 请求体 | `members[0].labels` | JSON body | string/object array | 是 | serializer 会标准化 |
| 请求体 | `members[0].tiers/products` | JSON body | array | 是 | serializer 可映射 |
| 查询参数 | `send_email` | `frame.options.send_email` | bool | 是 | 影响是否发 magic link |
| 查询参数 | `email_type` | `frame.options.email_type` | signin/signup/subscribe | 是 | 影响邮件类型 |
| 请求头 | `Authorization` | 管理 API 鉴权 | token | 是 | integration token 可用 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):122 注册：`router.post('/members', mw.authAdminApi, http(api.members.add));`
2. integration token 对 `members POST` 被 allowlist 放行，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):48。
3. serializer 在 [input/members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/input/members.js):66：
   - 把 `labels` 字符串转成对象
   - 若传 `tiers`，映射到 `products`
4. endpoint 在 [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):91：
   - 若需要邮件验证，会强制 `send_email=false`
   - 调用 `memberBREADService.add(frame.data.members[0], frame.options)`
5. `memberBREADService.add()` 在 [member-bread-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/services/member-bread-service.js):278：
   - 可附加 attribution
   - 调用 `memberRepository.create(data, options)`
   - 若带 `stripe_customer_id` 会尝试链接 Stripe customer
   - `options.send_email` 为真时发送 magic link 邮件
   - `data.comped` 为真时可设置 complimentary subscription
6. 这说明该接口不仅能创建 member，还可能触发：
   - 邮件发送
   - Stripe customer 关联
   - 补贴订阅

## 4. 漏洞列表

### 漏洞 1: integration token 可创建 member 并触发邮件/订阅相关副作用
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `members POST` 对 integration token 开放，且添加 member 不是单纯写入数据库，还可能发送 magic link 邮件、建立 Stripe 关联、授予 `comped` 权益。泄露的 integration token 因此具备明显的账户与业务操控能力。
- 漏洞触发数据流：
  `POST /ghost/api/admin/members` -> `tokenPermissionCheck` 放行 -> `memberBREADService.add()` -> `memberRepository.create()` -> 可选 `sendEmailWithMagicLink` / `linkStripeCustomer` / `setComplimentarySubscription`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/members?send_email=true&email_type=signin HTTP/1.1
Host: target
Authorization: Ghost <integration-token>
Content-Type: application/json

{
  "members": [{
    "email": "victim@example.com",
    "name": "Injected Member"
  }]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  -H 'Content-Type: application/json' \
  'https://target/ghost/api/admin/members?send_email=true&email_type=signin' \
  --data '{"members":[{"email":"victim@example.com","name":"Injected Member"}]}'
```
- 影响：
  可伪造 member、触发骚扰邮件、污染 CRM/订阅数据，甚至在配置允许时发放权益。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  邮箱唯一约束；部分 Stripe 逻辑要求已连接 Stripe。
- 绕过/失败原因分析：
  风险核心仍然是权限模型过宽。

### 漏洞 2: `comped` / `stripe_customer_id` 等高影响字段进入创建路径，需更细粒度权限
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  `add()` 对 `data.comped`、`data.stripe_customer_id` 有专门逻辑。这类字段显著高于普通 member 创建权限。如果 integration token 或广义 staff token 可提交这些字段，会扩大财务与权益面。
- 漏洞触发数据流：
  body -> `memberBREADService.add(data, options)` -> `linkStripeCustomer` / `setComplimentarySubscription`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/members HTTP/1.1
Host: target
Authorization: Ghost <token>
Content-Type: application/json

{
  "members": [{
    "email": "vip@example.com",
    "comped": true
  }]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H 'Authorization: Ghost TOKEN' \
  -H 'Content-Type: application/json' \
  https://target/ghost/api/admin/members \
  --data '{"members":[{"email":"vip@example.com","comped":true}]}'
```
- 影响：
  可能导致会员权益被错误授予或 Stripe 记录被错误关联。
- 利用前提：
  需要可用 token，且底层未对该字段额外拒绝。
- 现有防护：
  未连接 Stripe 时会拒绝 `comped/stripe_customer_id` 的部分路径。
- 绕过/失败原因分析：
  是否最终可利用需结合更底层字段白名单与权限检查验证。

## 5. 待验证点
- integration token 提交 `comped` / `stripe_customer_id` 的实际行为。
- `send_email` 是否可被通用集成批量滥用。

## 6. 结论
这是一个高影响写接口。主要问题是 integration token 权限过宽，且接口副作用远不止“创建一条 member 记录”。
