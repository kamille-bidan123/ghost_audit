# 接口审计报告

## 1. 审计入口
- 审计函数：`api.members.mrrStats`
- 路由/URL：`GET /ghost/api/admin/members/stats/mrr`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):132
  - [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):466
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 可用 |
| Cookie | `ghost-admin-api-session` | Header | session cookie | 是 | 后台会话模式 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):132 注册：`router.get('/members/stats/mrr', mw.authAdminApi, http(api.members.mrrStats));`
2. `tokenPermissionCheck` 在 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):59 对 `members GET` 放行 integration token。
3. endpoint 在 [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):466：
   - 调用 `membersService.api.events.getMRR()`
   - 将返回结果按币种转换为 `{currency, data:[{date,value}]}` 结构
4. `EventRepository.getMRR()` 在 [event-repository.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/repositories/event-repository.js):984：
   - 基于 `MemberPaidSubscriptionEvent.findAll({aggregateMRRDeltas:true})`
   - 计算每种货币的累计 MRR 时间序列
5. 该接口输出直接揭示了按货币拆分的经常性收入走势。

## 4. 漏洞列表

### 漏洞 1: integration token 可读取站点 MRR 与收入趋势
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `GET /members/stats/mrr` 暴露的是高度敏感的经营指标，但当前仅因资源名前缀是 `members`，就被 integration token 的 `GET` allowlist 放行。被窃取的集成 token 因此可以直接读取站点 MRR 变化曲线。
- 漏洞触发数据流：
  `GET /ghost/api/admin/members/stats/mrr`
  -> `tokenPermissionCheck` 放行 `members GET`
  -> `api.members.mrrStats`
  -> `events.getMRR()`
  -> 返回按币种聚合的 MRR 时间序列
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/members/stats/mrr HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/members/stats/mrr'
```
- 影响：
  可泄露商业规模、营收增长、币种分布和收入波动，对竞争情报与定向勒索都很有价值。
- 利用前提：
  需要有效 integration token 或后台会话。
- 现有防护：
  需要先通过 Admin API 鉴权。
- 绕过/失败原因分析：
  这是授权边界过宽问题，不是实现逻辑错误。

### 漏洞 2: 统计接口可作为低噪声财务侦察入口
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  与直接读取 member 或 subscription 详情相比，MRR 统计接口更容易被忽略，但足以让攻击者快速判断目标站点是否具有可观收入，进而决定是否进一步攻击支付和订阅管理接口。
- 漏洞触发数据流：
  request
  -> `mrrStats`
  -> `getMRR()`
  -> cumulative MRR response
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/members/stats/mrr HTTP/1.1
Host: target
Authorization: Ghost TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost TOKEN' \
  'https://target/ghost/api/admin/members/stats/mrr' | jq
```
- 影响：
  降低攻击前期侦察成本，帮助选择更高价值目标。
- 利用前提：
  需要有效 token。
- 现有防护：
  无额外细粒度授权控制。
- 绕过/失败原因分析：
  统计接口天然更隐蔽，因此更适合作为失陷后的情报入口。

## 5. 待验证点
- integration token 对其它财务统计接口如 `/stats/mrr`、`/stats/subscriptions` 的可达性。

## 6. 结论
这是一个直接暴露收入指标的高敏感接口。当前核心问题是 integration token 可读取 MRR 时间序列。
