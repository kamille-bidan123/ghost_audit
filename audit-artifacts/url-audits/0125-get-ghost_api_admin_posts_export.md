# 接口审计报告

## 1. 审计入口
- 审计函数：`api.posts.exportCSV`
- 路由/URL：`GET /ghost/api/admin/posts/export`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Query | `filter` | `frame.options.filter` | NQL filter | 是 | 控制导出对象 |
| Query | `order` / `limit` | `frame.options` | string/number | 是 | 控制输出规模 |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):30 注册为 `GET /ghost/api/admin/posts/export`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/posts.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/posts.js):72 的 `exportCSV`：
   - `permissions: {method:'browse'}`
   - 返回 `postsService.export(frame)`
3. `postsService.export()` 位于 [ghost/core/core/server/services/posts/posts-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/posts/posts-service.js):330，继续调用 `postsExporter.export(frame.options)`。
4. `postsExporter.export()` 位于 [ghost/core/core/server/services/posts/posts-exporter.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/posts/posts-exporter.js):28：
   - `Post.findPage({filter: filter ?? 'status:published,status:sent', order, limit, withRelated:[tiers,tags,authors,count.*,email]})`
   - 拉取 `Newsletter/Label/Product`
   - 生成 CSV 行，包括 `title/url/author/status/tags/post_access/email_recipients/newsletter_name/sends/opens/clicks/signups/paid_conversions/feedback_*`
5. 关键点：
   - 若不传 `filter`，默认只导出 `published/sent`
   - 但若显式传入 `filter`，会覆盖默认状态限制

## 4. 漏洞列表

### 漏洞 1: 调用方自定义 `filter` 会覆盖默认 `published,sent` 约束，可导出草稿/定时等未公开文章分析数据
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `postsExporter.export()` 只有在 `filter` 缺失时才默认使用 `status:published,status:sent`。一旦调用方显式传入 `filter`，就能覆盖该限制。例如 `status:draft` 或 `status:scheduled`。这意味着导出接口并非仅面向“已公开运营数据”，而是可被后台调用方用于导出未发布文章及其相关邮件/受众分析字段。
- 漏洞触发数据流：
  `GET /ghost/api/admin/posts/export?filter=status:draft`
  -> `api.posts.exportCSV`
  -> `postsService.export`
  -> `postsExporter.export({filter})`
  -> `Post.findPage({filter:'status:draft', ...})`
  -> CSV 导出
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/posts/export?filter=status:draft&limit=1000 HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -L 'https://target/ghost/api/admin/posts/export?filter=status:draft&limit=1000' \
  -H 'Authorization: Ghost REDACTED' \
  -o posts-draft.csv
```
- 影响：
  可批量导出未发布文章与其运营字段，是高价值内容与分析数据外流面。
- 利用前提：
  需要后台权限。
- 现有防护：
  默认 filter 限制仅在未提供 filter 时生效。

### 漏洞 2: 导出 CSV 包含邮件受众与增长分析字段，属于高敏感运营数据集合
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  导出结果包含 `email_recipients`、`newsletter_name`、`sends`、`opens`、`clicks`、`signups`、`paid_conversions` 等运营数据。即便不含原始 member 列表，也足以构成高价值商业情报。后台凭证泄露后，攻击者可用一条请求批量收集站点运营表现。
- 漏洞触发数据流：
  `GET /ghost/api/admin/posts/export`
  -> `postsExporter.export`
  -> 拼接 CSV 行
  -> `papaparse.unparse(models.data)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/posts/export?limit=1000 HTTP/1.1
```
- 漏洞利用脚本或命令行：
```bash
curl -L 'https://target/ghost/api/admin/posts/export?limit=1000' \
  -H 'Authorization: Ghost REDACTED' \
  -o post-analytics.csv
```
- 影响：
  可外流商业分析、受众策略和 newsletter 运营数据。
- 利用前提：
  需要后台权限。
- 现有防护：
  部分列会按全局配置裁剪。

## 5. 待验证点
- integration token 是否可访问 exportCSV。
- `limit` 上界与大导出对系统性能的影响。
- `filter` 是否允许组合出更隐蔽的内部文章集合，如特定 newsletter/tier。

## 6. 结论
这是一个高价值导出接口。最关键的问题是调用方提供的 `filter` 会覆盖默认只导出 published/sent 的设计，使草稿和定时文章也可被导出。
