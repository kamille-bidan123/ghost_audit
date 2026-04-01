# 接口审计报告

## 1. 审计入口
- 审计函数：`api.tiers.add`
- 路由/URL：`POST /ghost/api/admin/tiers`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):116
  - [tiers.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tiers.js):34
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求体 | `name` | JSON body | string | 是 | 必填 |
| 请求体 | `slug` | JSON body | string | 是 | 可选，默认由 name 生成 |
| 请求体 | `visibility` | JSON body | string | 是 | tier 可见性 |
| 请求体 | `description` / `benefits` | JSON body | mixed | 是 | 展示与权益描述 |
| 请求体 | `welcomePageURL` | JSON body | URL | 是 | 欢迎页 |
| 请求体 | `monthlyPrice` / `yearlyPrice` / `currency` | JSON body | mixed | 是 | 价格配置 |
| 请求体 | `trialDays` | JSON body | integer | 是 | 试用天数 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 可用 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):116 注册：`router.post('/tiers', mw.authAdminApi, http(api.tiers.add));`
2. `tokenPermissionCheck` 对 `tiers POST` 放行 integration token。
3. endpoint 在 [tiers.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tiers.js):34：
   - 仅验证 `name` 必填
   - 调用 `tiersService.api.add(frame.data)`
4. `TiersAPI.add()` 在 [tiers-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/tiers/tiers-api.js):144：
   - 拒绝 `type==='free'`
   - 通过 slug service 生成 slug
   - 调用 `Tier.create({...})`
   - 默认创建 `type:'paid'`、`status:'active'`
   - 持久化保存
5. 这意味着一次请求可直接创建新的付费 tier，并带入价格与试用配置。

## 4. 漏洞列表

### 漏洞 1: integration token 可创建新的付费 tiers
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `POST /tiers` 直接进入 tier 创建流程，会生成新的付费层级并持久化价格与展示信息。但当前该接口被 integration token allowlist 放行，导致外部集成一旦失陷即可污染核心定价体系。
- 漏洞触发数据流：
  `POST /ghost/api/admin/tiers`
  -> `tokenPermissionCheck` 放行 `tiers POST`
  -> `api.tiers.add`
  -> `tiersService.api.add`
  -> `Tier.create(...)`
  -> repository `save`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/tiers HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
Content-Type: application/json

{
  "name": "Rogue Tier",
  "monthlyPrice": 1,
  "yearlyPrice": 10,
  "currency": "usd"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  -H 'Content-Type: application/json' \
  'https://target/ghost/api/admin/tiers' \
  --data '{"name":"Rogue Tier","monthlyPrice":1,"yearlyPrice":10,"currency":"usd"}'
```
- 影响：
  可新增异常低价或欺骗性会员层级，污染支付和营销配置。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  免费 tier 不能通过此接口创建；域模型会校验部分数据合法性。
- 绕过/失败原因分析：
  数据校验不能替代权限最小化。

### 漏洞 2: tier 创建默认 `status:'active'`，提升错误配置即时影响面
- 结论：存在
- 漏洞等级：中高
- 漏洞原理：
  `TiersAPI.add()` 创建时默认 `status:'active'`。如果调用成功，恶意或错误 tier 可能无需额外启用步骤就进入有效配置集，扩大错误配置的即时影响。
- 漏洞触发数据流：
  body
  -> `TiersAPI.add()`
  -> `Tier.create({type:'paid', status:'active', ...})`
  -> repository `save`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/tiers HTTP/1.1
Host: target
Authorization: Ghost TOKEN
Content-Type: application/json

{
  "name": "Flash Tier",
  "trialDays": 365
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H 'Authorization: Ghost TOKEN' \
  -H 'Content-Type: application/json' \
  'https://target/ghost/api/admin/tiers' \
  --data '{"name":"Flash Tier","trialDays":365}'
```
- 影响：
  会让恶意或错误 tier 更快进入运营面和支付链路。
- 利用前提：
  需要 token，且域模型接受相应字段。
- 现有防护：
  域模型和 repository 可能限制部分不合理价格组合。
- 绕过/失败原因分析：
  即便字段校验严格，创建权限本身依然过宽。

## 5. 待验证点
- 新建 tier 是否会自动触发 Stripe product/price 同步或仅写本地模型。

## 6. 结论
这是最敏感的定价配置写接口之一。当前核心问题是 integration token 可以直接创建新的付费 tiers。
