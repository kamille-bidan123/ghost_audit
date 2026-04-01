# 接口审计报告

## 1. 审计入口
- 审计函数：`api.members.exportCSV`
- 路由/URL：`GET /ghost/api/admin/members/upload`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):136
  - [ghost/core/core/server/api/endpoints/members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):370
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `limit` | query string | string | 是 | 支持 `all` |
| 查询参数 | `filter` | query string | NQL/filter string | 是 | 影响导出成员集合 |
| 查询参数 | `search` | query string | string | 是 | 影响筛选 |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | `members GET` 在 integration token allowlist 中 |

## 3. 数据流分析

1. 路由定义位于 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):136，链路为：
   - `mw.authAdminApi`
   - `http(api.members.exportCSV)`
2. 控制器 [ghost/core/core/server/api/endpoints/members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):370：
   - 允许 `limit/filter/search`
   - 设置响应头为 CSV 下载
   - 调用 `membersService.export(frame.options)`
3. 输入序列化位于 [ghost/core/core/server/api/endpoints/utils/serializers/input/members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/input/members.js)：`exportCSV()` 复用 `browse()`，会默认附带 `labels` 相关处理。
4. 导出实现位于 [ghost/core/core/server/services/members/exporter/query.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/exporter/query.js)：
   - 若存在 `limit/filter/search`，先执行一次 `findPage(limit=all)` 取全部命中成员 ID
   - 再流式扫描 `members` 表
   - 每 1000 条聚合一次 tiers、labels、stripe_customer_id、newsletter 订阅数据
5. 输出序列化位于 [ghost/core/core/server/api/endpoints/utils/serializers/output/members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/members.js)：
   - 将成员格式化为 CSV
   - 导出字段包含 `email`、`name`、`note`、`labels`、`tiers`、`stripe_customer_id`
   - `papaparse.unparse(..., {escapeFormulae: true})` 已显式防御公式注入
6. 权限边界上，[ghost/core/core/server/web/api/endpoints/admin/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):56 将 `members: ['GET', 'PUT', 'DELETE', 'POST']` 放进 integration token allowlist，因此该下载接口也可被 integration token 调用。

## 4. 漏洞列表

### 漏洞 1: Integration token 可直接导出全量成员 CSV，存在高价值数据外泄风险
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  路由走 `mw.authAdminApi`，而 `tokenPermissionCheck` 对 `members GET` 直接放行。该接口返回的 CSV 含高价值成员数据，包含邮箱、备注、标签、订阅层级以及 `stripe_customer_id`。一旦 integration token 泄露，攻击者可无需后台会话直接批量导出会员数据。
- 漏洞触发数据流：
  `Authorization: Ghost <integration token>` -> `tokenPermissionCheck` 命中 `members GET` -> `api.members.exportCSV` -> `membersService.export()` -> CSV 流式返回。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/members/upload?limit=all HTTP/1.1
  Host: target
  Authorization: Ghost <integration-token>
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -L 'https://target/ghost/api/admin/members/upload?limit=all' \
    -H 'Authorization: Ghost INTEGRATION_TOKEN' \
    -o members.csv
  ```
- 影响：
  可批量泄露会员 PII、运营标签和部分计费关联标识。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  需要认证；CSV 输出已启用 `escapeFormulae`。
- 绕过/失败原因分析：
  不需要绕过，问题是权限模型本身允许该导出接口被 token 调用。

### 漏洞 2: 支持 `limit=all` 与复杂筛选，存在高成本全量导出导致的数据库资源消耗风险
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  导出链路在筛选场景下会先执行一次“取全部命中 ID”的查询，再执行流式导出，并在每个 batch 内额外查询 labels、tiers、stripe_customer_id、newsletter 订阅关系。攻击者可通过 `limit=all` 和高成本筛选反复触发全量导出，形成长时间数据库和 I/O 占用。
- 漏洞触发数据流：
  `GET /members/upload?limit=all&filter=...` -> `models.Member.findPage(limit=all)` -> `knex('members').stream()` -> 每 1000 条执行 4 组关联查询 -> CSV 序列化 -> 持续占用 DB/CPU/网络。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/members/upload?limit=all&search=a HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  while true; do
    curl -s 'https://target/ghost/api/admin/members/upload?limit=all' \
      -H 'Authorization: Ghost TOKEN' > /dev/null
  done
  ```
- 影响：
  在大成员库站点上会带来可观的数据库、CPU 和网络开销，影响后台可用性。
- 利用前提：
  需要后台权限或 integration token。
- 现有防护：
  使用流式导出，避免一次性把全部记录放入内存。
- 绕过/失败原因分析：
  流式处理缓解了峰值内存，但无法消除整体查询成本。

### 漏洞 3: 导出 CSV 包含 `stripe_customer_id`，超出常规运营导出的最小暴露面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  CSV 导出字段列表显式包含 `stripe_customer_id`。该字段不是普通运营人员处理会员名单时必需的数据，却能被当前接口直接导出，增加了计费系统关联标识暴露面。
- 漏洞触发数据流：
  `membersService.export()` 查询 `members_stripe_customers` -> `processMembersData()` 填入 `stripe_customer_id` -> `serializers/output/members.js` 写入 CSV。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/members/upload?limit=all HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -L 'https://target/ghost/api/admin/members/upload?limit=all' \
    -H 'Authorization: Ghost TOKEN' \
    | head
  ```
- 影响：
  一旦导出文件泄露，攻击者能把站内会员与外部 Stripe 客户对象关联起来。
- 利用前提：
  需要接口访问权限。
- 现有防护：
  无字段级最小化控制。
- 绕过/失败原因分析：
  这是接口设计层面的数据最小化问题。

## 5. 待验证点
- 需要结合实际角色权限确认哪些 staff token 可触发该导出。
- 需要在大数据量站点上实测 `limit=all` 的数据库负载。
- 需要确认业务上是否确实需要在导出 CSV 中暴露 `stripe_customer_id`。

## 6. 结论
`GET /ghost/api/admin/members/upload` 没有明显的注入类实现缺陷，但它是高价值的数据导出入口。最突出的风险是 integration token 也能调用，且导出内容包含大量 PII 与计费关联标识；其次是全量导出链路本身成本不低，容易被滥用为资源消耗接口。
