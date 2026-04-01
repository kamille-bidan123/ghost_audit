# 接口审计报告

## 1. 审计入口
- 审计函数：`api.tags.read`
- 路由/URL：`GET /ghost/api/admin/tags/:id`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.data.id` | tag id | 是 | 目标标签 ID |
| Query | `include` / `filter` / `fields` | `frame.options` | string/list | 是 | 控制输出范围 |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):107 注册为 `GET /ghost/api/admin/tags/:id`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/tags.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tags.js):36 的 `read`：
   - 接受 `id/slug/visibility`
   - `permissions: true`
   - 调用 `models.Tag.findOne(frame.data, frame.options)`
3. 若查询不到则返回 `NotFoundError`；否则直接返回 tag model。
4. `Tag.findOne` 允许额外 option `visibility`，见 [ghost/core/core/server/models/tag.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/tag.js):152。

## 4. 漏洞列表

### 漏洞 1: 单对象读取允许按 `visibility` 辅助过滤，存在 internal/public 标签枚举边界
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  `read` 的 data 中包含 `visibility`，而 `Tag.findOne` 也允许 `visibility` 作为 permitted option。若后台或集成调用方可组合 `id + visibility`、`slug + visibility` 做差异化探测，则可用于识别 internal tag 的存在与状态。
- 漏洞触发数据流：
  `GET /ghost/api/admin/tags/:id?visibility=internal`
  -> `api.tags.read`
  -> `models.Tag.findOne(frame.data, frame.options)`
  -> 按 visibility 边界读取
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/tags/TAG_ID?visibility=internal HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/admin/tags/TAG_ID?visibility=internal' \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  主要是标签可见性与内部分类存在性的后台枚举问题。
- 利用前提：
  需要后台权限。

## 5. 待验证点
- `visibility` 在 admin read 请求里是否真的参与查询，还是被 serializer/validator 忽略。
- 返回模型中是否包含 `codeinjection_*`、`canonical_url` 等高风险字段的完整值。
- integration token 对 tags.read 的权限粒度。

## 6. 结论
该接口未见明显高危实现缺陷，主要是后台标签详情读取面。需要继续确认 `visibility` 过滤与输出字段是否过宽。
