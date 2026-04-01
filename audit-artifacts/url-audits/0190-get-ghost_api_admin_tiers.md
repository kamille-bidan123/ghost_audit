# 接口审计报告

## 1. 审计入口
- 审计函数：`api.tiers.browse`
- 路由/URL：`GET /ghost/api/admin/tiers`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):115
  - [tiers.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tiers.js):6
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `limit` | Query string | integer/string | 是 | 浏览参数 |
| 查询参数 | `fields` | Query string | string | 是 | 字段筛选 |
| 查询参数 | `filter` | Query string | mixed | 是 | 代码要求 mongo query object |
| 查询参数 | `order` / `page` / `debug` | Query string | mixed | 是 | 浏览参数 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 可用 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):115 注册：`router.get('/tiers', mw.authAdminApi, http(api.tiers.browse));`
2. `tokenPermissionCheck` 在 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):57 对 `tiers GET` 放行 integration token。
3. endpoint 在 [tiers.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tiers.js):6：
   - `permissions: {docName:'products'}`
   - 调用 `tiersService.api.browse(frame.options)`
4. `TiersAPI.browse()` 在 [tiers-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/tiers/tiers-api.js):49：
   - 若 `filter` 是字符串则直接报错，要求 mongo query object
   - 调用 repository `getAll(options)`
   - 返回包含 `meta.pagination` 的 tier 列表
5. 输出 serializer 在 [output/tiers.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/tiers.js):1 会返回：
   - `id/name/slug/description`
   - `active/type/visibility`
   - `currency/monthly_price/yearly_price/trial_days`
   - `welcome_page_url`

## 4. 漏洞列表

### 漏洞 1: integration token 可枚举全部 tiers 与定价信息
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  tiers 是会员定价和权益体系的核心配置对象，但 `tiers GET` 被 integration token allowlist 放行。攻击者可据此直接获取所有 tier 的名称、slug、可见性、月付/年付价格和试用天数。
- 漏洞触发数据流：
  `GET /ghost/api/admin/tiers`
  -> `tokenPermissionCheck` 放行 `tiers GET`
  -> `api.tiers.browse`
  -> `tiersService.api.browse`
  -> serializer 返回完整 tier 列表
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/tiers HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/tiers'
```
- 影响：
  可泄露会员定价、试用策略和 tier 命名，辅助定向攻击支付与订阅链路。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  需要通过 Admin API 鉴权。
- 绕过/失败原因分析：
  风险是授权模型而非读取实现。

### 漏洞 2: tier 列表可作为支付面侦察基础数据
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  通过 tiers 列表，攻击者可以识别哪些付费层级处于 active、其可见性如何、试用天数多长，从而选择更具吸引力或更容易滥用的目标 tier。
- 漏洞触发数据流：
  request
  -> `tiersService.api.browse`
  -> `serializeTier()`
  -> response 中的 pricing/visibility/trial fields
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/tiers HTTP/1.1
Host: target
Authorization: Ghost TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost TOKEN' \
  'https://target/ghost/api/admin/tiers' | jq
```
- 影响：
  降低后续构造 offer、subscription、coupon 攻击的成本。
- 利用前提：
  需要 token。
- 现有防护：
  无最小化返回控制。
- 绕过/失败原因分析：
  tiers 本身就是高价值配置对象，返回过于完整。

## 5. 待验证点
- integration token 提交字符串型 `filter` 是否会在 serializer 层先转换，还是稳定触发错误。

## 6. 结论
这是支付配置面的关键读接口。主要风险是 integration token 可枚举完整定价与试用策略。
