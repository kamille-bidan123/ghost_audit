# 接口审计报告

## 1. 审计入口
- 审计函数：`api.emails.cancelScheduledAnalytics`
- 路由/URL：`DELETE /ghost/api/admin/emails/analytics`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):363
  - [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):167
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 不可调用 |

## 3. 数据流分析

1. 路由位于 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):363。
2. 控制器 [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):167 直接调用 `emailAnalytics.service.cancelScheduled()`。
3. `cancelScheduled()` 在 [ghost/core/core/server/services/email-analytics/email-analytics-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/email-analytics/email-analytics-service.js):241：
   - 如果存在 scheduled data 且正在运行，则设置 `canceled = true`
   - 如果存在 scheduled data 且未运行，则清空为仅含 `jobName` 的对象
   - 没有基于请求来源或任务 owner 做隔离

## 4. 漏洞列表

### 漏洞 1: 任意具备后台权限的操作者都可取消全局邮件分析任务，存在功能级拒绝服务风险
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `cancelScheduled()` 操作的是全局 `#fetchScheduledData`，没有区分是谁创建的任务，也没有更细粒度授权。任何能调到该接口的人都可以取消其他管理员发起的分析 backfill。
- 漏洞触发数据流：
  `DELETE /emails/analytics` -> `cancelScheduled()` -> 若 running 则标记 `canceled=true`，否则直接清空全局 scheduled 状态。
- 漏洞触发 URL 参数构造：
  ```http
  DELETE /ghost/api/admin/emails/analytics HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X DELETE 'https://target/ghost/api/admin/emails/analytics' \
    -H 'Authorization: Ghost STAFF_TOKEN'
  ```
- 影响：
  可直接中断合法的邮件分析回填任务，影响运营数据完整性。
- 利用前提：
  需要后台权限。
- 现有防护：
  integration token 不可用。
- 绕过/失败原因分析：
  这是全局单槽任务没有 owner/role 隔离的直接结果。

### 漏洞 2: 可与调度接口配合形成“占坑-取消”循环，干扰分析系统稳定运行
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  攻击者既可调用 `PUT /emails/:id/analytics` 安排任务，也可调用本接口取消任务。两者配合可以让分析系统长期处于调度变化和取消状态，影响 backfill 的完成率和可预测性。
- 漏洞触发数据流：
  `schedule()` 写入全局任务 -> `cancelScheduled()` 标记取消或清空 -> 再次 `schedule()` -> 循环。
- 漏洞触发 URL 参数构造：
  ```http
  DELETE /ghost/api/admin/emails/analytics HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  while true; do
    curl -s -X PUT 'https://target/ghost/api/admin/emails/EMAIL_ID/analytics' \
      -H 'Authorization: Ghost TOKEN' > /dev/null
    curl -s -X DELETE 'https://target/ghost/api/admin/emails/analytics' \
      -H 'Authorization: Ghost TOKEN' > /dev/null
  done
  ```
- 影响：
  持续干扰邮件分析作业的执行与完成。
- 利用前提：
  需要后台权限。
- 现有防护：
  无专门频率控制。
- 绕过/失败原因分析：
  全局状态机天生容易受到这种管理面扰动。

### 漏洞 3: 取消操作无显式响应语义与审计反馈，容易造成静默破坏
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  接口只是调用 `cancelScheduled()`，没有看到额外的 owner 校验、确认机制或显式审计反馈。恶意用户可以低噪音地反复取消任务。
- 漏洞触发数据流：
  `DELETE /emails/analytics` -> `cancelScheduled()` -> 全局状态变更。
- 漏洞触发 URL 参数构造：
  ```http
  DELETE /ghost/api/admin/emails/analytics HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  watch -n 2 "curl -s -X DELETE 'https://target/ghost/api/admin/emails/analytics' -H 'Authorization: Ghost TOKEN'"
  ```
- 影响：
  增加排障难度，可能造成运营方误以为 backfill 本身失败。
- 利用前提：
  需要后台权限。
- 现有防护：
  未在此链路中看到额外审计增强。
- 绕过/失败原因分析：
  需结合日志系统确认是否已有足够审计。

## 5. 待验证点
- 需要验证取消中的 running 任务是否会立刻中止，还是仅在下一轮检查时退出。
- 需要确认后台操作日志中是否记录了该取消行为。

## 6. 结论
`DELETE /ghost/api/admin/emails/analytics` 是全局分析任务的杀开关。它的风险不在于数据泄露，而在于任何有权限的后台主体都能中断别人发起的分析作业，功能级 DoS 风险明确。
