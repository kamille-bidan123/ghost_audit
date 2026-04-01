# 接口审计报告

## 1. 审计入口
- 审计函数：`api.emails.scheduleAnalytics`
- 路由/URL：`PUT /ghost/api/admin/emails/:id/analytics`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):362
  - [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):149
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL path | string | 是 | 指定邮件记录 |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 不可调用 |

## 3. 数据流分析

1. 路由位于 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):362。
2. 控制器 [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):149：
   - 根据 `id` 读取 `models.Email.findOne(frame.data, frame.options)`
   - 以邮件 `created_at` 作为 `begin`
   - 以 `min(now - 1h, created_at + 7d)` 作为 `end`
   - 调用 `emailAnalytics.service.schedule({begin,end})`
3. `schedule()` 位于 [ghost/core/core/server/services/email-analytics/email-analytics-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/email-analytics/email-analytics-service.js):218：
   - 若已有 `#fetchScheduledData.running`，抛出 `ValidationError`
   - 否则把新的 `begin/end` 写入全局 `#fetchScheduledData`
   - 没有按邮件 ID 维度做队列化，而是全局单槽调度

## 4. 漏洞列表

### 漏洞 1: 任意邮件都可触发全局邮件分析 backfill 调度，存在高成本后台作业 DoS 面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口会把指定邮件的时间窗口转换成全局 `email-analytics-scheduled` 任务，而不是单独的 per-email 轻量查询。攻击者可以反复选择不同时间跨度的邮件来触发 backfill，使后台长期处于分析任务处理中。
- 漏洞触发数据流：
  `PUT /emails/:id/analytics` -> `models.Email.findOne()` -> 计算 `begin/end` -> `emailAnalytics.service.schedule()` 写入全局调度 -> 后续 worker 执行 scheduled fetch。
- 漏洞触发 URL 参数构造：
  ```http
  PUT /ghost/api/admin/emails/EMAIL_ID/analytics HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  for id in $(cat email_ids.txt); do
    curl -s -X PUT "https://target/ghost/api/admin/emails/$id/analytics" \
      -H 'Authorization: Ghost STAFF_TOKEN'
  done
  ```
- 影响：
  可诱导邮件分析系统持续进行 backfill，消耗外部 API 配额、数据库和处理资源。
- 利用前提：
  需要后台权限。
- 现有防护：
  运行中任务会阻止再次调度。
- 绕过/失败原因分析：
  攻击者可在任务空闲时重复触发；全局单槽并不能阻止持续滥用。

### 漏洞 2: 调度窗口由邮件创建时间决定，老邮件可被用来构造长时间跨度分析任务
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `begin` 直接取邮件 `created_at`，`end` 至多到创建后 7 天或当前时间前 1 小时。对历史邮件而言，这会触发一段完整的 7 天分析回溯窗口，成本明显高于短时查询。
- 漏洞触发数据流：
  老邮件 ID -> `created_at` 很早 -> `begin=created_at, end=min(now-1h, created_at+7d)` -> scheduled fetch 拉长时间窗口。
- 漏洞触发 URL 参数构造：
  ```http
  PUT /ghost/api/admin/emails/OLD_EMAIL_ID/analytics HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X PUT 'https://target/ghost/api/admin/emails/OLD_EMAIL_ID/analytics' \
    -H 'Authorization: Ghost TOKEN'
  ```
- 影响：
  增加外部 provider 轮询与聚合成本。
- 利用前提：
  需要存在历史邮件。
- 现有防护：
  `end` 被限制为 7 天上限窗口。
- 绕过/失败原因分析：
  7 天窗口本身仍然足以构成高成本回溯任务。

### 漏洞 3: 全局单槽调度可被滥用为“占坑”，阻断合法分析请求
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `schedule()` 若检测到 `#fetchScheduledData.running` 为真就拒绝新请求。恶意操作者可以在空闲时持续排入新任务，使其他管理员无法按需调度合法的 analytics backfill。
- 漏洞触发数据流：
  恶意用户调用 `schedule()` -> 全局 `#fetchScheduledData` 被占用 -> 其他用户请求时得到 `Already fetching scheduled events`。
- 漏洞触发 URL 参数构造：
  ```http
  PUT /ghost/api/admin/emails/EMAIL_ID/analytics HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  watch -n 2 "curl -s -X PUT 'https://target/ghost/api/admin/emails/EMAIL_ID/analytics' -H 'Authorization: Ghost TOKEN'"
  ```
- 影响：
  可构成后台功能层面的拒绝服务和资源争用。
- 利用前提：
  需要后台权限。
- 现有防护：
  只有“运行中不能重复调度”的互斥，没有配额或队列隔离。
- 绕过/失败原因分析：
  这是全局状态机设计带来的争用风险。

## 5. 待验证点
- 需要实测一次 scheduled analytics 任务的真实资源消耗和执行时间。
- 需要确认不同 staff 角色是否都有调用权限。
- 需要确认 provider API 配额是否会因此受明显影响。

## 6. 结论
`PUT /ghost/api/admin/emails/:id/analytics` 是这一组里最有 DoS 价值的接口之一。它看起来像“单邮件分析”，实际却驱动全局 backfill 调度，具备明显的资源消耗和功能争用风险。
