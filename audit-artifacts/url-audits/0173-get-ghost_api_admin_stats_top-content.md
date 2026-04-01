# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.topContent`
- 路由/URL：`GET /ghost/api/admin/stats/top-content`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js` -> `ghost/core/core/server/api/endpoints/stats.js` -> `ghost/core/core/server/services/stats/content-stats-service.js`
- 认证要求：`mw.authAdminApi`；需要后台 session 或 staff/admin token。integration token 会被 `tokenPermissionCheck` 拒绝，因为 `stats` 不在 allowlist 中。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 查询参数 | `date_from` | Querystring | `YYYY-MM-DD` | 是 | 可选 |
| 查询参数 | `date_to` | Querystring | `YYYY-MM-DD` | 是 | 可选 |
| 查询参数 | `timezone` | Querystring | 时区字符串 | 是 | 可选 |
| 查询参数 | `member_status` | Querystring | 字符串 | 是 | 可选，无代码白名单 |
| 查询参数 | `post_type` | Querystring | 字符串 | 是 | 可选，常见值 `post/page` |
| 查询参数 | `post_uuid` | Querystring | UUID 字符串 | 是 | 可选 |
| 查询参数 | `pathname` | Querystring | URL path | 是 | 可选 |
| 查询参数 | `device` | Querystring | 字符串 | 是 | 可选 |
| 查询参数 | `location` | Querystring | 地区代码 | 是 | 可选 |
| 查询参数 | `source` | Querystring | 字符串 | 是 | 可选；允许空串表示 Direct |
| 查询参数 | `utm_source` | Querystring | 字符串 | 是 | 可选 |
| 查询参数 | `utm_medium` | Querystring | 字符串 | 是 | 可选 |
| 查询参数 | `utm_campaign` | Querystring | 字符串 | 是 | 可选 |
| 查询参数 | `utm_content` | Querystring | 字符串 | 是 | 可选 |
| 查询参数 | `utm_term` | Querystring | 字符串 | 是 | 可选 |
| 认证凭据 | Session / Staff Token / Admin Token | Header/Cookie | Cookie / `Authorization` | 是 | integration token 被拒绝 |

## 3. 数据流分析
1. 路由定义位于 `ghost/core/core/server/web/api/endpoints/admin/routes.js`：
   `router.get('/stats/top-content', mw.authAdminApi, http(api.stats.topContent));`
2. `mw.authAdminApi` 认证链同前；`tokenPermissionCheck` 会拒绝 integration token 访问 `/stats/*`。
3. endpoint 位于 `ghost/core/core/server/api/endpoints/stats.js` 的 `topContent`：
   - 接受 14 个查询参数
   - 权限声明为 `permissions: {docName: 'posts', method: 'browse'}`
   - 使用 `statsService.cache`
   - `query(frame)` 调用 `statsService.api.getTopContent(frame.options)`
4. `ghost/core/core/server/services/stats/stats-service.js` 的 `getTopContent(options)` 直接调用 `content.getTopContent(options)`。
5. `ghost/core/core/server/services/stats/content-stats-service.js` 的 `getTopContent(options)`：
   - 如果 `tinybirdClient` 未初始化，直接返回 `{data: []}`
   - 否则调用 `fetchRawTopContentData(options)` 获取 Tinybird 原始结果
   - 再通过 `enrichTopContentData(rawData, options.post_type)` 做数据库/URL service 补充
6. `fetchRawTopContentData(options)`：
   - 把 snake_case 转成 camelCase 后传给 `tinybirdClient.fetch('api_top_pages', tinybirdOptions)`
   - 其中 `post_uuid/pathname/device/location/source/utm_*` 全部可控透传
7. `ghost/core/core/server/services/stats/utils/tinybird.js`：
   - `buildRequest` 会把这些参数直接变成 Tinybird URL 查询串
   - 固定附加 `site_uuid`
   - 请求超时设置为 10 秒
8. `enrichTopContentData(...)`：
   - `lookupPostTitles(uuids, postType)` 直接查本地 `posts(uuid,title,id,type)`
   - 对没有 `post_uuid` 的路径，调用 `urlService.getResource(pathname)` 推断标题和资源类型
   - 返回时会附加 `post_id/title/post_type/url_exists`
9. 输出敏感点：
   - 访问量最高路径的 `pathname`
   - 对应 `post_uuid/post_id/title/post_type`
   - 来源、设备、地域、UTM 过滤后的运营画像

## 4. 漏洞列表

### 漏洞 1: 高价值内容与路径分析数据对具备 `posts:browse` 权限的后台主体可见
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  本接口使用 `posts:browse` 作为权限门槛，但实际返回的是 analytics 层的热门路径、访问量、内容标题和资源类型，不只是文章清单。具备文章浏览权限的后台主体因此可查询站点内容热点、路径命中与活动来源维度。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/top-content` -> `mw.authAdminApi` -> `api.stats.topContent` -> `statsService.getTopContent` -> `contentStatsService.fetchRawTopContentData`(Tinybird) -> `enrichTopContentData`(DB + urlService)。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/top-content?date_from=2026-03-01&date_to=2026-03-31&source=google&utm_campaign=spring-sale HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
Accept: application/json
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/top-content?date_from=2026-03-01&date_to=2026-03-31&source=google&utm_campaign=spring-sale"
```
- 影响：
  可暴露热门内容、营销活动效果和访问路径结构，属于运营情报泄露面。
- 利用前提：
  需要后台 session、staff token 或 admin token。
- 现有防护：
  integration token 被拒绝；需要后台身份。
- 绕过/失败原因分析：
  问题不在未授权，而在 analytics 权限绑定偏宽。

### 漏洞 2: 过滤参数几乎无白名单，可能放大外部 analytics 查询成本
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  `member_status/post_type/pathname/device/location/source/utm_*` 均被直接透传到 Tinybird 请求中，代码未见长度、枚举或组合复杂度限制。虽然 pipe 名固定且超时为 10 秒，不像 SSRF；但大量变化参数会造成缓存碎片化和外部 analytics 查询成本上升。
- 漏洞触发数据流：
  Querystring -> `api.stats.topContent` -> `fetchRawTopContentData` -> `tinybird.buildRequest` -> `request.get(Tinybird URL, timeout=10000)`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/top-content?date_from=2024-01-01&date_to=2026-04-01&pathname=%2Fsome%2Fvery%2Flong%2Fpath&source=&utm_source=aaaaaaaaaaaaaaaa HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/top-content?date_from=2024-01-01&date_to=2026-04-01&pathname=/some/very/long/path&source=&utm_source=aaaaaaaaaaaaaaaa"
```
- 影响：
  可能导致 Tinybird 查询增多、缓存命中率下降和 stats 面响应时间上升。
- 利用前提：
  需要后台身份且站点已启用 web analytics。
- 现有防护：
  pipe 名固定，不是任意 URL；请求超时 10 秒；未启用 analytics 时直接返回空数组。
- 绕过/失败原因分析：
  当前证据不足以证明可稳定 DoS，但输入缺少白名单/范围控制是明确事实。

### 漏洞 3: URL service 回填会暴露非文章资源标题与路径存在性
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  对没有 `post_uuid` 的访问路径，`enrichTopContentData` 会调用 `urlService.getResource(pathname)` 推断标题与资源类型，并返回 `url_exists`。这会把 tags/authors/homepage 等非文章资源的标题和是否存在暴露给调用方。
- 漏洞触发数据流：
  Tinybird path hit -> `enrichTopContentData` -> `urlService.getResource(pathname)` -> 回包包含 `title/resourceType/url_exists`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/top-content?pathname=/tag/security/ HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/top-content?pathname=/tag/security/"
```
- 影响：
  可辅助枚举可访问资源和导航结构。
- 利用前提：
  需要后台身份与已有 analytics 命中数据。
- 现有防护：
  仅后台可见。
- 绕过/失败原因分析：
  风险较低，但属于额外元数据暴露。

## 5. 待验证点
- 需要运行态确认 `api_top_pages` pipe 是否对返回数量、时间跨度和路径过滤做了额外限制。
- `statsService.cache` 是否会缓存高基数 filter 组合，值得进一步检查 TTL 与 eviction 策略。

## 6. 结论
该接口的核心风险不在传统注入，而在 analytics 数据暴露和外部查询成本。代码已把 Tinybird 访问固定到预设 pipe，并在 analytics 未启用时返回空结果，但权限面仍偏宽，且过滤参数缺少白名单与时间范围限制。
