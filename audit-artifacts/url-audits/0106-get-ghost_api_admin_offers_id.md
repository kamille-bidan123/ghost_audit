# 接口审计报告

## 1. 审计入口
- 审计函数：`api.offers.read`
- 路由/URL：`GET /ghost/api/admin/offers/:id`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):128
  - [offers.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/offers.js):26
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | Offer ID | 是 | 目标优惠对象 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 可用 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):128 注册：`router.get('/offers/:id', mw.authAdminApi, http(api.offers.read));`
2. `tokenPermissionCheck` 对 `offers GET` 放行 integration token。
3. endpoint 在 [offers.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/offers.js):26：
   - 从 `frame.data.id` 取路径参数
   - 调用 `offersService.api.getOffer(frame.data)`
   - 若不存在则 404
4. `OffersAPI.getOffer()` 在 [offers-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/offers/application/offers-api.js):33：
   - 在事务中调用 repository `getById(id)`
   - 返回 DTO
5. 该接口适合配合 browse 结果对单个 offer 做精细读取。

## 4. 漏洞列表

### 漏洞 1: integration token 可读取任意单个 offer 详情
- 结论：存在
- 漏洞等级：中高
- 漏洞原理：
  单 offer 详情接口通常会返回更完整的营销/折扣元数据，但当前 `offers GET` 被 integration token allowlist 放行。攻击者可在枚举 offer 列表后，进一步按 ID 拉取具体配置。
- 漏洞触发数据流：
  `GET /ghost/api/admin/offers/:id`
  -> `tokenPermissionCheck` 放行 `offers GET`
  -> `api.offers.read`
  -> `offersService.api.getOffer`
  -> repository `getById`
  -> 返回 offer DTO
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/offers/64f0offer0123456789abcde HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/offers/64f0offer0123456789abcde'
```
- 影响：
  可用于精确还原单个优惠对象的配置，辅助后续折扣滥用或配置投毒。
- 利用前提：
  需要有效 token，且已知或可枚举 offer ID。
- 现有防护：
  需要通过 Admin API 鉴权。
- 绕过/失败原因分析：
  只要 browse 可用，read 的利用门槛就很低。

### 漏洞 2: 结合 browse/read 可形成完整优惠资产映射
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口单独看只是详情读取，但与 `GET /offers` 组合后，攻击者可以先枚举所有 offer，再逐个读取详情，形成完整的优惠资产地图。
- 漏洞触发数据流：
  `GET /offers` 枚举 ID
  -> `GET /offers/:id` 拉取详情
  -> 汇总全部优惠配置
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/offers/64f0offer0123456789abcde HTTP/1.1
Host: target
Authorization: Ghost TOKEN
```
- 漏洞利用脚本或命令行：
```bash
for id in $(curl -s -H 'Authorization: Ghost TOKEN' 'https://target/ghost/api/admin/offers' | jq -r '.offers[].id'); do
  curl -s -H 'Authorization: Ghost TOKEN' "https://target/ghost/api/admin/offers/$id";
done
```
- 影响：
  有助于攻击者掌握完整促销策略、活动生命周期和潜在 coupon 关系。
- 利用前提：
  需要 browse 与 read 均可达。
- 现有防护：
  无额外最小化返回策略。
- 绕过/失败原因分析：
  风险主要来自接口组合而非单点实现缺陷。

## 5. 待验证点
- 单 offer DTO 是否暴露 coupon ID、限制条件或 Stripe 侧映射信息。

## 6. 结论
这是 offers 资产面的详情读取接口。核心问题仍然是 integration token 可达，且它和 browse 组合后可完整还原优惠配置。
