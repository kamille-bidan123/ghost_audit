# 接口审计报告

## 1. 审计入口
- 审计函数：`membersService.api.middleware.updateSubscription` -> `MemberController.updateSubscription`
- 路由/URL：`PUT /members/api/subscriptions/:id`
- 文件位置：[app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js#L113)
- 认证要求：依赖 body 中 `identity` token

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | 订阅 ID |
| Body | `identity` | JSON Body | token string | 是 | member 身份令牌 |
| Body | `cancel_at_period_end` | JSON Body | boolean | 是 | 取消订阅 |
| Body | `smart_cancel` | JSON Body | boolean | 是 | 智能取消 |
| Body | `cancellation_reason` | JSON Body | string | 是 | 最长 500 |
| Body | `priceId` | JSON Body | string | 是 | Ghost StripePrice ID |
| Body | `tierId` | JSON Body | string | 是 | 目标 tier |
| Body | `cadence` | JSON Body | string | 是 | month/year 等 |

## 3. 数据流分析
1. 路由在 [app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js#L113) 注册为 `PUT /members/api/subscriptions/:id`。
2. 该接口没有显式 body parser 中间件，但 members middleware 路由层会处理 JSON body；核心认证依赖 `req.body.identity`。
3. 控制器 [member-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/controllers/member-controller.js#L71)：
   - 要求至少出现 `cancel_at_period_end / priceId / smart_cancel / tierId+cadence`
   - 解析并校验 `cancellation_reason`
   - 用 `tokenService.decodeToken(identity)` 解出 `email`
4. 认证成功后，所有订阅修改都以 `email` 作为 member 查找条件进入 repository，见 [member-repository.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/repositories/member-repository.js#L1567)。
5. `updateSubscription()` 会先根据 `email` 找 member，再从 `member.related('stripeSubscriptions')` 里按 `subscription_id` 查询订阅。
6. 根据参数不同，它会调用 Stripe 更新：
   - 换 tier/cadence
   - 用 Ghost `priceId` 切换价格
   - `cancel_at_period_end`
   - `smart_cancel` 走取消或到期取消分支
7. repository 不接受任意 member id，只接受 `identity -> email -> member -> owned subscription` 这一条链。

## 4. 漏洞列表

### 漏洞 1: `identity` 持有即授权，泄露后可直接修改订阅
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口的核心授权完全依赖 `identity` token。只要攻击者获取到有效 identity，就可以针对该 member 的订阅执行换价、取消、智能取消等高影响操作，无需额外密码、magic link 或 OTC 校验。
- 漏洞触发数据流：
  `PUT /members/api/subscriptions/:id`
  -> `MemberController.updateSubscription`
  -> `tokenService.decodeToken(identity)`
  -> `email`
  -> `memberRepository.updateSubscription`
  -> 查找 member + owned subscription
  -> Stripe 修改订阅
- 漏洞触发 URL 参数构造：
```http
PUT /members/api/subscriptions/sub_123 HTTP/1.1
Host: target
Content-Type: application/json

{
  "identity": "<stolen-identity-token>",
  "cancel_at_period_end": true,
  "cancellation_reason": "test"
}
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/members/api/subscriptions/sub_123' \
  -X PUT \
  -H 'Content-Type: application/json' \
  --data '{"identity":"<stolen-identity-token>","cancel_at_period_end":true,"cancellation_reason":"test"}'
```
- 影响：
  可直接取消或变更受害者订阅，造成收入与用户体验损失。
- 利用前提：
  需要有效 identity token。
- 现有防护：
  订阅必须属于 token 对应邮箱的 member；integration/admin token 不适用。
- 修复建议：
  对高风险订阅修改增加重新认证或近期 magic link/OTC 证明。

## 5. 待验证点
- 需要确认 identity token 的过期时间、绑定范围与重放防护强度。
- 需要确认该路由是否总是能收到 JSON body；当前 app.js 未显式挂载 bodyParser。

## 6. 结论
这个接口本身没有明显越权 bug，但它是一个高价值“持有 identity 即可改订阅”的授权面，identity 泄露后影响直接且明显。
