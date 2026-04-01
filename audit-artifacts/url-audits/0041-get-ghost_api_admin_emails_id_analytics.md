# 接口审计报告

## 1. 审计入口
- 审计函数：`api.emails.analyticsStatus`
- 路由/URL：`GET /ghost/api/admin/emails/:id/analytics`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):361
  - [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):138
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL path | string | 是 | 实际未被 `query()` 使用 |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 不可调用 |

## 3. 数据流分析

1. 路由定义在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):361。
2. 控制器 [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):138 的 `analyticsStatus.query()` 不读取 `frame.data.id`，而是直接返回 `emailAnalytics.service.getStatus()`。
3. `getStatus()` 位于 [ghost/core/core/server/services/email-analytics/email-analytics-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/email-analytics/email-analytics-service.js):117，返回整个邮件分析服务的全局状态对象：
   - `latest`
   - `missing`
   - `scheduled`
   - `latestOpened`
4. 这些状态对象包含作业运行态信息，例如：
   - `running`
   - `jobName`
   - `lastEventTimestamp`
   - `lastBegin`
   - `schedule.begin/end`
   - `canceled`
5. 输出序列化器 [ghost/core/core/server/api/endpoints/utils/serializers/output/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/emails.js):33 会将状态对象原样赋值给响应。

## 4. 漏洞列表

### 漏洞 1: 名义上按邮件 ID 查询，实际返回全局邮件分析作业状态，存在跨对象信息泄露
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  URL 形式是 `/emails/:id/analytics`，但后端完全忽略 `:id`，返回的是全局 `emailAnalytics` 运行状态。结果是任意邮件 ID 都能查看系统级分析作业状态，而不是单封邮件的分析状态。
- 漏洞触发数据流：
  `GET /emails/ANY_ID/analytics` -> `api.emails.analyticsStatus.query()` -> `emailAnalytics.service.getStatus()` -> 全局状态对象返回。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails/1/analytics HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/emails/1/analytics' \
    -H 'Authorization: Ghost STAFF_TOKEN'
  ```
- 影响：
  泄露系统级分析作业计划、时间窗口和运行状态，不符合接口路径语义。
- 利用前提：
  需要后台权限。
- 现有防护：
  需要鉴权。
- 绕过/失败原因分析：
  问题来自实现与路由语义不一致。

### 漏洞 2: 返回全局调度窗口与时间戳，暴露分析处理滞后和后台作业节奏
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `getStatus()` 返回的对象包含 last run / schedule 时间窗口等内部运行态。攻击者可以据此推断邮件分析延迟、作业是否积压以及何时有 backfill/scheduled fetch。
- 漏洞触发数据流：
  `getStatus()` -> 原样 JSON 输出 -> 包含 `lastEventTimestamp`, `lastBegin`, `schedule.begin/end`, `running`, `canceled` 等。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails/EMAIL_ID/analytics HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  watch -n 5 "curl -s 'https://target/ghost/api/admin/emails/1/analytics' -H 'Authorization: Ghost TOKEN' | jq ."
  ```
- 影响：
  提供后台分析系统的运行情报，有助于攻击者选择干扰时机。
- 利用前提：
  需要后台权限。
- 现有防护：
  无字段裁剪。
- 绕过/失败原因分析：
  这是原样输出运行态对象导致的信息泄露。

### 漏洞 3: 可被高频轮询，形成后台分析状态探针与轻度 DoS 面
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  虽然 `getStatus()` 本身不执行重查询，但接口可以被高频轮询用于探测后台分析系统状态变化，并增加 API 噪音。
- 漏洞触发数据流：
  高频 `GET /emails/:id/analytics` -> `getStatus()` -> 内存对象返回。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails/1/analytics HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  while true; do
    curl -s 'https://target/ghost/api/admin/emails/1/analytics' \
      -H 'Authorization: Ghost TOKEN' > /dev/null
  done
  ```
- 影响：
  更多偏侦察和噪音制造，不是高成本操作。
- 利用前提：
  需要后台权限。
- 现有防护：
  未见显式 rate limit。
- 绕过/失败原因分析：
  实际影响需结合 API 网关限制验证。

## 5. 待验证点
- 需要抓取真实响应字段，确认状态对象包含哪些内部属性。
- 需要确认前端是否把它误当成“单邮件 analytics”使用。

## 6. 结论
`GET /ghost/api/admin/emails/:id/analytics` 的主要问题是接口语义和实现不一致。它不是读取单封邮件分析，而是暴露全局邮件分析作业状态，属于典型的内部运行态信息泄露口。
