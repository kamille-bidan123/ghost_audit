# 接口审计报告

## 1. 审计入口
- 审计函数：`api.offers.browse`
- 路由/URL：`GET /ghost/api/admin/offers`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):126
  - [offers.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/offers.js):11
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `filter` | Query string | NQL string | 是 | 可按状态等条件筛选 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 可用 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):126 注册：`router.get('/offers', mw.authAdminApi, http(api.offers.browse));`
2. `tokenPermissionCheck` 在 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):60 对 `offers GET` 放行 integration token。
3. endpoint 在 [offers.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/offers.js):11：
   - 允许 `filter`
   - 调用 `offersService.api.listOffers(frame.options)`
4. `OffersAPI.listOffers()` 在 [offers-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/offers/application/offers-api.js):128：
   - 开启事务
   - 调用 repository `getAll({filter})`
   - 返回所有匹配 offer 的 DTO
5. Offers DTO 通常会包含折扣码、coupon、tier、cadence、状态等营销与计费相关配置。

## 4. 漏洞列表

### 漏洞 1: integration token 可枚举全部 offers 与营销折扣配置
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  offers 是直接影响折扣、促销和计费策略的配置对象，但当前 `offers GET` 被 integration token allowlist 放行。攻击者可借此枚举所有活动/历史 offer，了解站点的优惠策略和潜在 coupon 绑定关系。
- 漏洞触发数据流：
  `GET /ghost/api/admin/offers`
  -> `tokenPermissionCheck` 放行 `offers GET`
  -> `api.offers.browse`
  -> `offersService.api.listOffers`
  -> repository `getAll(filter)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/offers?filter=status:active HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/offers?filter=status:active'
```
- 影响：
  可泄露促销策略、可用优惠活动和潜在 coupon/tier 关系，帮助后续针对支付链路发起更精准攻击。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  需要通过 Admin API 鉴权。
- 绕过/失败原因分析：
  风险来源于授权面过宽，而不是 offer 查询本身。

### 漏洞 2: `filter` 可作为低噪声营销资产侦察入口
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  攻击者可借由 `filter=status:active`、按 tier/cadence 等条件筛选，快速识别当前在线优惠活动与适用范围。这类侦察成本低，且通常不如修改接口那样容易被注意。
- 漏洞触发数据流：
  `filter`
  -> `listOffers({filter})`
  -> repository `getAll`
  -> response DTO list
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/offers?filter=status:active HTTP/1.1
Host: target
Authorization: Ghost TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost TOKEN' \
  'https://target/ghost/api/admin/offers?filter=status:active' | jq
```
- 影响：
  便于绘制优惠资产面，辅助后续构造购买链或折扣滥用攻击。
- 利用前提：
  需要 token。
- 现有防护：
  无额外最小化返回控制。
- 绕过/失败原因分析：
  即便不修改任何数据，读接口已提供足够多的业务情报。

## 5. 待验证点
- DTO 是否包含原始 coupon id/code 等更敏感字段。

## 6. 结论
这是一个促销配置读接口。当前主要问题是 integration token 可直接枚举 offers 和活动折扣配置。
