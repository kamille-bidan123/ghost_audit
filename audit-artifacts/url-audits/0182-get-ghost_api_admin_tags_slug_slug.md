# 接口审计报告

## 1. 审计入口
- 审计函数：`api.tags.read`
- 路由/URL：`GET /ghost/api/admin/tags/slug/:slug`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `slug` | `frame.data.slug` | tag slug | 是 | 目标标签 slug |
| Query | `include` / `fields` / `filter` | `frame.options` | string/list | 是 | 控制返回 |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):108 注册为 `GET /ghost/api/admin/tags/slug/:slug`。
2. 该路由与 `GET /tags/:id` 共用 [ghost/core/core/server/api/endpoints/tags.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tags.js):36 的 `read`。
3. `models.Tag.findOne(frame.data, frame.options)` 会以 slug 作为定位键查询标签。
4. `Tag.onSaving()` 中 slug 会被 `generateSlug()` 规范化并去重，因此 slug 可作为稳定查询入口。

## 4. 漏洞列表

### 漏洞 1: slug 读取接口为后台提供了更易猜测的标签枚举入口
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  与按 ID 读取相比，slug 往往来自公开 URL、主题模板或内容导出，更容易被枚举。该接口允许后台调用方按 slug 直接读取标签详情，因此在后台凭证泄露场景中，攻击者可以更高效地基于已知 slug 列表收集标签元数据和内部标签状态。
- 漏洞触发数据流：
  `GET /ghost/api/admin/tags/slug/:slug`
  -> `api.tags.read`
  -> `models.Tag.findOne({slug}, frame.options)`
  -> 返回标签详情
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/tags/slug/news HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/admin/tags/slug/news' \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  主要是后台信息收集效率提升。
- 利用前提：
  需要后台权限。
- 现有防护：
  `mw.authAdminApi`。

## 5. 待验证点
- slug 读取能否命中 internal tag，及其与 public tag 的差异化返回。
- 返回对象是否包含 `codeinjection_*`、`canonical_url` 等高风险字段。
- integration token 是否可使用 slug 读取。

## 6. 结论
该接口不是独立高危点，但它降低了标签枚举成本。与标签详情读取接口结合后，适合在后台情报收集中批量使用。
