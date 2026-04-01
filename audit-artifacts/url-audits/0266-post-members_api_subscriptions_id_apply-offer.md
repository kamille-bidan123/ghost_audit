# 接口审计报告

## 1. 审计入口
- 审计函数：`membersService.api.middleware.applyOfferToSubscription` -> `MemberController.applyOfferToSubscription`
- 路由/URL：`POST /members/api/subscriptions/:id/apply-offer`
- 文件位置：[app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js#L116)
- 认证要求：依赖 body 中 `identity` token

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | 订阅 ID |
| Body | `identity` | JSON Body | token string | 是 | member 身份令牌 |
| Body | `offer_id` | JSON Body | string | 是 | offer ID |

## 3. 数据流分析
1. 路由在 [app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js#L116) 注册为 `POST /members/api/subscriptions/:id/apply-offer`。
2. 控制器 [member-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/controllers/member-controller.js#L215)：
   - 要求 `identity`
   - 要求 `offer_id`
   - 通过 `tokenService.decodeToken(identity)` 解出 `email`
   - 调用 `paymentsService.getCouponForOffer(offerId)`
   - 调用 `memberRepository.applyOfferToSubscription(...)`
3. repository [member-repository.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/repositories/member-repository.js#L1662) 会做一系列校验：
   - member 必须存在
   - subscription 必须属于该 member
   - subscription 必须处于 active 状态
   - 当前 subscription 不能已有 offer
   - 不能在 trial 中
   - offer 必须存在且 `status=active`
   - 不允许 trial/signup offer
   - retention offer 与当前订阅 tier/cadence 必须匹配
   - 防重复 redemption
4. 校验通过后，最终会更新 Stripe subscription trial end 或为订阅添加 coupon。

## 4. 漏洞列表

### 漏洞 1: `identity` 泄露后可为订阅应用 retention offer
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  与订阅更新接口相同，这个接口的授权完全基于 `identity` token。只要拿到受害者的 identity，攻击者就可以为其订阅应用某些可用 offer，直接影响价格、续费窗口或 retention 行为。
- 漏洞触发数据流：
  `POST /members/api/subscriptions/:id/apply-offer`
  -> `MemberController.applyOfferToSubscription`
  -> `tokenService.decodeToken(identity)`
  -> `email`
  -> `memberRepository.applyOfferToSubscription`
  -> offer/subscription 校验
  -> Stripe 应用 coupon 或 free_months
- 漏洞触发 URL 参数构造：
```http
POST /members/api/subscriptions/sub_123/apply-offer HTTP/1.1
Host: target
Content-Type: application/json

{
  "identity": "<stolen-identity-token>",
  "offer_id": "offer_123"
}
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/members/api/subscriptions/sub_123/apply-offer' \
  -X POST \
  -H 'Content-Type: application/json' \
  --data '{"identity":"<stolen-identity-token>","offer_id":"offer_123"}'
```
- 影响：
  可改变受害者订阅价格或试用/赠送月份逻辑，影响收入与账单完整性。
- 利用前提：
  需要有效 identity token，且存在可用 offer。
- 现有防护：
  offer 状态、订阅状态、tier/cadence、重复 redemption 校验。
- 修复建议：
  对 offer 应用增加近期用户交互证明，或限制可从 member API 直接应用的 offer 类型。

## 5. 待验证点
- 需要确认 offer ID 是否容易从前端或其他接口枚举。
- 需要确认 `paymentsService.getCouponForOffer()` 对无效/隐藏 offer 的返回行为。

## 6. 结论
该接口的主要风险仍是“持有 identity 即可操作高价值账单对象”，虽然 offer 校验链相对完整。
