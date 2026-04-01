# 接口审计报告

## 1. 审计入口
- 审计函数：`api.emails.retry`
- 路由/URL：`PUT /ghost/api/admin/emails/:id/retry`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):358
  - [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):56
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL path | string | 是 | 目标邮件 ID |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 不可调用 |

## 3. 数据流分析

1. `api.emails.retry` 在 [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):56 中直接调用 `emailService.controller.retryFailedEmail(frame)`。
2. `retryFailedEmail()` 位于 [ghost/core/core/server/services/email-service/email-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/email-service/email-controller.js):81：
   - 根据 `id` 读取 Email 模型
   - 找不到则 404
   - 调用 `service.retryEmail(email)`
3. `retryEmail()` 位于 [ghost/core/core/server/services/email-service/email-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/email-service/email-service.js):186：
   - 先加载关联 `post`
   - 若 post 不是 `published/sent` 则拒绝
   - 执行 `checkLimits()`
   - 若 email 当前状态为 `failed`，先把状态改回 `pending`
   - 调用 `batchSendingService.scheduleEmail(email)`
4. `batchSendingService.scheduleEmail()` 的状态锁逻辑允许从 `pending` 或 `failed` 切到 `submitting`，并进一步驱动批次创建和发送。

## 4. 漏洞列表

### 漏洞 1: 重试接口可重复触发批量发送调度，存在高价值邮件发送 DoS 与误发风险
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `retry` 不只是改状态，而是重新进入批量发送调度链路。具备后台权限的攻击者可以对失败邮件不断触发重试，持续占用邮件发送、分批、数据库重试和外部邮件 provider 资源。
- 漏洞触发数据流：
  `PUT /emails/:id/retry` -> `retryEmail()` -> `email.save({status:'pending'})` -> `batchSendingService.scheduleEmail(email)` -> 后续发送任务运行。
- 漏洞触发 URL 参数构造：
  ```http
  PUT /ghost/api/admin/emails/EMAIL_ID/retry HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  while true; do
    curl -s -X PUT 'https://target/ghost/api/admin/emails/EMAIL_ID/retry' \
      -H 'Authorization: Ghost STAFF_TOKEN' > /dev/null
  done
  ```
- 影响：
  可造成发送队列积压、provider 配额消耗，甚至导致重复发送或运营事故。
- 利用前提：
  需要目标邮件处于可重试语义链路中。
- 现有防护：
  post 必须为 `published/sent`；会做发送额度检查。
- 绕过/失败原因分析：
  接口本身就是调度入口，关键风险是缺少操作频率控制与更细粒度幂等。

### 漏洞 2: 仅在 `status === failed` 时改回 `pending`，但后续仍直接调度，状态机边界容易产生争用
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `retryEmail()` 即使邮件当前不是 `failed`，仍会调用 `scheduleEmail(email)`。而底层状态锁允许从 `pending/failed` 进入 `submitting`。这意味着并发重试和状态竞争下，接口更像“尝试重新调度”而不只是“重试失败邮件”。
- 漏洞触发数据流：
  `retryEmail()` -> 非 failed 邮件不改状态 -> `scheduleEmail(email)` -> `updateStatusLock(..., 'submitting', ['pending','failed'])`
- 漏洞触发 URL 参数构造：
  ```http
  PUT /ghost/api/admin/emails/EMAIL_ID/retry HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  seq 1 20 | xargs -I{} -P 20 curl -s -X PUT \
    'https://target/ghost/api/admin/emails/EMAIL_ID/retry' \
    -H 'Authorization: Ghost TOKEN'
  ```
- 影响：
  并发场景下可能造成调度争用、重复尝试或异常错误路径。
- 利用前提：
  需要运行态并发触发。
- 现有防护：
  底层状态锁会拒绝不符合预期的状态切换。
- 绕过/失败原因分析：
  需要并发测试确认是否会出现重复调度或错误泛洪。

### 漏洞 3: 重试接口无单独 rate limit，容易被滥用为外部邮件 provider 配额消耗器
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  与测试邮件接口不同，这里没有额外的 `previewEmailLimiter` 一类保护。恶意操作者可以在一组失败邮件上高频点击重试，持续消耗发送基础设施和第三方配额。
- 漏洞触发数据流：
  高频 `PUT /emails/:id/retry` -> `scheduleEmail()` -> 批次发送 -> provider API。
- 漏洞触发 URL 参数构造：
  ```http
  PUT /ghost/api/admin/emails/:id/retry HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  for id in $(cat failed_email_ids.txt); do
    curl -s -X PUT "https://target/ghost/api/admin/emails/$id/retry" \
      -H 'Authorization: Ghost TOKEN' > /dev/null
  done
  ```
- 影响：
  造成成本和可用性压力。
- 利用前提：
  需要后台权限。
- 现有防护：
  `checkLimits()` 会做部分额度校验。
- 绕过/失败原因分析：
  额度校验不等于重试频控，仍有滥用窗口。

## 5. 待验证点
- 需要并发测试 `retry` 是否会造成重复发送或状态争用异常。
- 需要核实 `checkLimits()` 的具体覆盖面和阈值。

## 6. 结论
`PUT /ghost/api/admin/emails/:id/retry` 是邮件发送链路中的高影响操作口。它最值得关注的是调度与配额滥用，而不是经典注入问题。
