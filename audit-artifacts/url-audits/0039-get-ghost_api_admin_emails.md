# 接口审计报告

## 1. 审计入口
- 审计函数：`api.emails.browse`
- 路由/URL：`GET /ghost/api/admin/emails`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):356
  - [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):16
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `limit` | query string | number/string | 是 | 控制分页大小 |
| 查询参数 | `fields` | query string | string | 是 | 影响输出字段裁剪 |
| 查询参数 | `filter` | query string | filter string | 是 | 影响邮件集合 |
| 查询参数 | `order` | query string | string | 是 | 影响排序 |
| 查询参数 | `page` | query string | number | 是 | 影响分页 |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 不在 `emails` allowlist 中 |

## 3. 数据流分析

1. 路由位于 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):356，链路为 `mw.authAdminApi -> http(api.emails.browse)`。
2. 控制器 [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):16 允许 `limit/fields/filter/order/page`，并直接调用 `models.Email.findPage(frame.options)`。
3. `emails` 模型见 [ghost/core/core/server/models/email.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/email.js)，默认字段包含：
   - `status`
   - `recipient_filter`
   - `track_opens`
   - `track_clicks`
   - `feedback_enabled`
   - `delivered_count`
   - `opened_count`
   - `failed_count`
   - `source_type`
4. 该接口不走专门输出映射器，因此会依赖模型默认序列化结果把邮件记录直接返回给前端。
5. 权限方面，`admin middleware` 的 integration token allowlist 中没有 `emails` 实体，因此此接口默认只接受后台 session 或 staff token。

## 4. 漏洞列表

### 漏洞 1: 邮件列表接口可能直接暴露邮件内容元数据和投递统计，属于高价值运营情报面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口直接对 `models.Email.findPage()` 的结果做返回，没有额外的最小化映射层。邮件列表天然包含主题、发送状态、分群规则、打开/投递/失败计数等高价值运营数据，可被后台低权限操作者批量枚举。
- 漏洞触发数据流：
  `GET /ghost/api/admin/emails` -> `models.Email.findPage(frame.options)` -> 默认模型序列化 -> 返回邮件列表和统计字段。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails?limit=50&order=created_at%20desc HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/emails?limit=50' \
    -H 'Authorization: Ghost STAFF_TOKEN'
  ```
- 影响：
  暴露邮件发送历史、投递规模和运营节奏，为后续钓鱼、业务推断和竞争情报收集提供数据。
- 利用前提：
  需要后台权限。
- 现有防护：
  integration token 不可用；需要认证。
- 绕过/失败原因分析：
  问题来自数据最小化不足，而不是认证缺失。

### 漏洞 2: 支持宽松分页和过滤枚举，存在后台情报批量抓取与高频查询 DoS 面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口允许 `limit/filter/order/page` 直接进入 `findPage()`。攻击者可高频翻页导出完整邮件历史，或者用复杂过滤/排序反复压测邮件表查询。
- 漏洞触发数据流：
  `GET /emails?limit=...&page=...&filter=...` -> `models.Email.findPage(frame.options)` -> 数据库分页/排序查询 -> JSON 返回。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails?limit=100&page=1 HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  for p in $(seq 1 200); do
    curl -s "https://target/ghost/api/admin/emails?limit=100&page=$p" \
      -H 'Authorization: Ghost TOKEN' > /dev/null
  done
  ```
- 影响：
  可批量抓取全部邮件记录，且在高频调用时增加数据库负载。
- 利用前提：
  需要后台权限。
- 现有防护：
  未在该链路看到专门 rate limit。
- 绕过/失败原因分析：
  需要结合数据库索引和网关限流进一步验证实际成本。

### 漏洞 3: `fields` 参数可由客户端控制，存在字段级暴露边界不清的风险
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  `browse` 接口允许客户端提供 `fields`，但当前代码未在 endpoint 层限制具体可选字段集合。若底层 ORM/序列化未做额外约束，可能扩大返回字段面。
- 漏洞触发数据流：
  `fields` -> `frame.options.fields` -> `models.Email.findPage(frame.options)` -> 影响 ORM 查询/返回字段。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails?fields=html,plaintext,source,error HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/emails?fields=html,plaintext,source,error' \
    -H 'Authorization: Ghost TOKEN'
  ```
- 影响：
  若底层允许，会扩大邮件内容和错误细节暴露面。
- 利用前提：
  需要实际验证 Bookshelf/模型对 `fields` 的处理。
- 现有防护：
  endpoint 层未显式放行敏感字段。
- 绕过/失败原因分析：
  需运行态确认字段选择是否生效。

## 5. 待验证点
- 需要实际抓取响应，确认默认返回字段集和 `fields` 的真实效果。
- 需要确认不同 staff 角色是否都可查看全部邮件历史。
- 需要在大邮件表上测试高频翻页的数据库成本。

## 6. 结论
`GET /ghost/api/admin/emails` 的主要风险在于它是高价值邮件运营情报枚举口。没有看到明显实现级注入缺陷，但数据最小化和高频抓取的 DoS 面都值得关注。
