# 接口审计报告

## 1. 审计入口
- 审计函数：`api.emails.browseFailures`
- 路由/URL：`GET /ghost/api/admin/emails/:id/recipient-failures`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):360
  - [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):108
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL path | string | 是 | 邮件 ID |
| 查询参数 | `limit`/`fields`/`filter`/`order`/`page` | query string | string | 是 | 影响分页 |
| 查询参数 | `include` | query string | string | 是 | 允许 `member`, `email_recipient` |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 不可调用 |

## 3. 数据流分析

1. `browseFailures` 在 [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):108：
   - 接收 `id`
   - 构造 `email_id:'${frame.data.id}' + (filter)`
   - 调用 `models.EmailRecipientFailure.findPage({...frame.options, filter})`
2. 输入序列化器 [ghost/core/core/server/api/endpoints/utils/serializers/input/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/input/emails.js) 会把 `include=email_recipient` 转成内部关系名 `emailRecipient`。
3. 输出映射器 [ghost/core/core/server/api/endpoints/utils/serializers/output/mappers/email-failures.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/mappers/email-failures.js) 返回：
   - failure 字段：`code`, `enhanced_code`, `message`, `severity`, `failed_at`, `event_id`
   - 可选 `member`：`id`, `uuid`, `name`, `email`, `avatar_image`
   - 可选 `email_recipient`：`member_email`, `member_name`, `processed_at`, `opened_at`, `failed_at` 等

## 4. 漏洞列表

### 漏洞 1: 失败收件人接口可直接暴露成员邮箱、姓名和失败原因，存在明显 PII 泄露面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  当 `include=member,email_recipient` 时，接口会直接返回失败收件人的邮箱、姓名、uuid、头像和失败原因。这使后台低权限操作者能按邮件维度枚举出具体失败用户及其失败细节。
- 漏洞触发数据流：
  `GET /emails/:id/recipient-failures?include=member,email_recipient` -> `EmailRecipientFailure.findPage()` -> mapper 输出 `member.email/name` 和 `email_recipient.member_email/member_name`。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails/EMAIL_ID/recipient-failures?include=member,email_recipient HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/emails/EMAIL_ID/recipient-failures?include=member,email_recipient' \
    -H 'Authorization: Ghost STAFF_TOKEN'
  ```
- 影响：
  泄露成员 PII 与退信细节，可用于用户画像、钓鱼和邮件地址清洗。
- 利用前提：
  需要后台权限。
- 现有防护：
  `include` 白名单仅允许两个关系。
- 绕过/失败原因分析：
  问题来自默认就允许暴露高敏字段。

### 漏洞 2: 暴露 SMTP/Provider 失败码和 `event_id`，有助于攻击者分析邮件投递链路
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  响应中的 `code`, `enhanced_code`, `severity`, `event_id`, `message` 会泄露下游邮件服务和收件服务器返回的失败语义，可被用于分析投递策略、防护强度和清洗结果。
- 漏洞触发数据流：
  provider failure event -> `email_recipient_failures` 表 -> `browseFailures()` -> mapper 返回失败详情。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails/EMAIL_ID/recipient-failures HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/emails/EMAIL_ID/recipient-failures' \
    -H 'Authorization: Ghost TOKEN'
  ```
- 影响：
  增加对邮件基础设施和用户邮箱状态的洞察。
- 利用前提：
  需要后台权限。
- 现有防护：
  无专门脱敏。
- 绕过/失败原因分析：
  这是失败分析接口的天然暴露面。

### 漏洞 3: 高分页失败记录查询存在 PII 枚举与数据库压力双重风险
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口支持 `limit/page/filter/order`，攻击者可以对同一邮件或一组邮件高频翻页，批量导出所有失败收件人及其状态，同时放大数据库查询负载。
- 漏洞触发数据流：
  `GET /recipient-failures?limit=...&page=...` -> `EmailRecipientFailure.findPage()` -> 分页返回。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails/EMAIL_ID/recipient-failures?limit=100&page=1 HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  for p in $(seq 1 100); do
    curl -s "https://target/ghost/api/admin/emails/EMAIL_ID/recipient-failures?limit=100&page=$p&include=member" \
      -H 'Authorization: Ghost TOKEN' > /dev/null
  done
  ```
- 影响：
  既能枚举大量 PII，也能增加 DB 压力。
- 利用前提：
  需要后台权限。
- 现有防护：
  integration token 不可调用。
- 绕过/失败原因分析：
  仍需运行态评估查询成本。

## 5. 待验证点
- 需要抓取真实样本确认 `message` 与 `event_id` 的敏感程度。
- 需要确认 failure 记录是否默认对所有 staff 可见。

## 6. 结论
`GET /ghost/api/admin/emails/:id/recipient-failures` 是这组接口里数据敏感度最高的一个，直接暴露失败成员身份和失败细节，PII 风险明显。
