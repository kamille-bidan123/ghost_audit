# 接口审计报告

## 1. 审计入口
- 审计函数：`api.members.memberStats`
- 路由/URL：`GET /ghost/api/admin/members/stats/count`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):131
  - [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):447
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 可用 |
| Cookie | `ghost-admin-api-session` | Header | session cookie | 是 | 后台会话模式 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):131 注册：`router.get('/members/stats/count', mw.authAdminApi, http(api.members.memberStats));`
2. `tokenPermissionCheck` 对 `members GET` 放行 integration token。
3. endpoint 在 [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):447：
   - 调用 `membersService.api.events.getStatuses()`
   - 将累计结果转为 `{date, paid, free, comped}`
   - 额外计算 `total`
4. `EventRepository.getStatuses()` 在 [event-repository.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/repositories/event-repository.js):1015：
   - 基于 `MemberStatusEvent.findAll({aggregateStatusCounts:true})`
   - 计算累计 paid/free/comped 时间序列
5. 返回值可直接反映站点 member 规模与增长轨迹。

## 4. 漏洞列表

### 漏洞 1: integration token 可读取站点 member 总量与增长时间序列
- 结论：存在
- 漏洞等级：中高
- 漏洞原理：
  尽管这是统计接口，但它直接暴露了 paid/free/comped 的累计趋势和当前总量。这类经营指标对外部集成并非总是必要，一旦 token 泄露，攻击者可快速掌握站点的用户规模与付费结构。
- 漏洞触发数据流：
  `GET /ghost/api/admin/members/stats/count`
  -> `tokenPermissionCheck` 放行 `members GET`
  -> `api.members.memberStats`
  -> `events.getStatuses()`
  -> 返回累计 member 统计
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/members/stats/count HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/members/stats/count'
```
- 影响：
  可泄露经营体量、增长趋势和付费会员占比，为竞争情报和定向攻击提供基础。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  需要通过 Admin API 鉴权。
- 绕过/失败原因分析：
  这是数据授权过宽问题，不是实现缺陷。

### 漏洞 2: 统计接口可被用作低噪声资产侦察入口
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  与完整 member 列表相比，统计接口访问噪声更低，也更不容易触发业务侧注意。攻击者可以先通过该接口确认站点是否有付费会员、是否处于增长期，再决定是否进一步攻击支付或会员接口。
- 漏洞触发数据流：
  `GET /members/stats/count`
  -> `memberStats`
  -> `paid/free/comped/total`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/members/stats/count HTTP/1.1
Host: target
Authorization: Ghost TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost TOKEN' \
  'https://target/ghost/api/admin/members/stats/count' | jq
```
- 影响：
  降低攻击前期侦察成本，帮助筛选高价值目标。
- 利用前提：
  需要持有 token 或后台会话。
- 现有防护：
  无额外细粒度授权控制。
- 绕过/失败原因分析：
  统计接口天然不显眼，因此更适合作为失陷后的情报面。

## 5. 待验证点
- integration token 是否还可读取其他成员经营指标接口，如 `mrr`、`subscriptions`。

## 6. 结论
这是一个经营指标暴露接口。虽然不直接修改数据，但 integration token 可读取 member 增长和付费结构，具备明显的情报价值。
