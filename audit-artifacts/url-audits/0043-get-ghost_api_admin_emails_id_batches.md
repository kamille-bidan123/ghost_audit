# 接口审计报告

## 1. 审计入口
- 审计函数：`api.emails.browseBatches`
- 路由/URL：`GET /ghost/api/admin/emails/:id/batches`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):359
  - [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):67
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL path | string | 是 | 邮件 ID |
| 查询参数 | `limit`/`fields`/`filter`/`order`/`page` | query string | string | 是 | 影响分页查询 |
| 查询参数 | `include` | query string | string | 是 | 允许 `count.recipients` |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 不可调用 |

## 3. 数据流分析

1. 控制器 [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):67 接收 `id` 和分页参数。
2. 它构造过滤条件：
   - 基础部分：`email_id:'${frame.data.id}'`
   - 若用户另传 `filter`，则拼为 `email_id:'${id}'+(${frame.options.filter})`
3. 最终调用 `models.EmailBatch.findPage({...frame.options, filter})`。
4. 输出映射器 [ghost/core/core/server/api/endpoints/utils/serializers/output/mappers/email-batches.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/mappers/email-batches.js) 返回字段：
   - `provider_id`
   - `status`
   - `member_segment`
   - `error_status_code`
   - `error_message`
   - `error_data`
   - 可选 `count.recipients`

## 4. 漏洞列表

### 漏洞 1: 批次接口暴露 provider 级错误详情与错误数据，存在高价值投递基础设施情报泄露
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  响应映射器会直接返回 `provider_id`、`error_status_code`、`error_message`、`error_data`。这些字段能暴露外部邮件服务商返回的内部错误、批次标识和失败上下文，对攻击者极具情报价值。
- 漏洞触发数据流：
  `GET /emails/:id/batches` -> `models.EmailBatch.findPage()` -> `email-batches` mapper -> 返回 provider 错误数据。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails/EMAIL_ID/batches?include=count.recipients HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/emails/EMAIL_ID/batches?include=count.recipients' \
    -H 'Authorization: Ghost STAFF_TOKEN'
  ```
- 影响：
  泄露外部 provider 行为、批次划分和错误上下文，帮助攻击者分析发送基础设施。
- 利用前提：
  需要后台权限。
- 现有防护：
  `include` 被限制为 `count.recipients`。
- 绕过/失败原因分析：
  核心暴露来自默认批次字段，而不是 `include`。

### 漏洞 2: 允许叠加自定义 `filter`，存在高频分页/过滤查询带来的 DoS 面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口把用户传入的 `filter` 与固定 `email_id` 过滤拼接后直接交给 `findPage()`。攻击者可在大量邮件 ID 上反复分页和过滤，增加数据库负载。
- 漏洞触发数据流：
  `id + filter + page + order` -> 拼接 NQL filter -> `EmailBatch.findPage()` -> 数据库分页查询。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails/EMAIL_ID/batches?limit=100&page=1&order=created_at%20desc HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  for p in $(seq 1 100); do
    curl -s "https://target/ghost/api/admin/emails/EMAIL_ID/batches?limit=100&page=$p" \
      -H 'Authorization: Ghost TOKEN' > /dev/null
  done
  ```
- 影响：
  可被用来高频拉取批次历史并增加 DB 压力。
- 利用前提：
  需要后台权限。
- 现有防护：
  过滤字符串前缀固定为目标邮件 ID。
- 绕过/失败原因分析：
  仍需运行态评估 NQL 解析与索引成本。

### 漏洞 3: `error_data` 原样返回，可能包含过多下游 provider 调试细节
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  mapper 直接返回 `error_data`。该字段可能包含 provider 返回的原始 JSON、请求上下文或内部诊断信息，具体敏感度取决于写入来源。
- 漏洞触发数据流：
  provider/batch 失败 -> `EmailBatch.error_data` 持久化 -> `browseBatches()` 返回 -> mapper 直接输出。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails/EMAIL_ID/batches HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/emails/EMAIL_ID/batches' \
    -H 'Authorization: Ghost TOKEN' | jq .
  ```
- 影响：
  若内容丰富，可能泄露 provider 请求上下文或内部调试信息。
- 利用前提：
  需要存在失败批次。
- 现有防护：
  无明显脱敏。
- 绕过/失败原因分析：
  需实际查看样本数据。

## 5. 待验证点
- 需要抓取真实响应，确认 `error_data` 的内容粒度。
- 需要测试 `filter` 的可表达能力和查询成本。

## 6. 结论
`GET /ghost/api/admin/emails/:id/batches` 主要风险在于批次级 provider 错误详情暴露，以及它可被用来高频枚举邮件投递基础设施状态。
