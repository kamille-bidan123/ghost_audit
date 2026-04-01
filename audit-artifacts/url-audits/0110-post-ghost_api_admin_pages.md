# 接口审计报告

## 1. 审计入口
- 审计函数：`api.pages.add`
- 路由/URL：`POST /ghost/api/admin/pages`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):59
  - [pages.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/pages.js):85
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求体 | `pages[0].html` | JSON body | HTML string | 是 | `source=html` 时参与转换 |
| 请求体 | `pages[0].mobiledoc/lexical` | JSON body | JSON/string | 是 | 富文本内容 |
| 请求体 | `pages[0].authors/tags/tiers/visibility/status` 等 | JSON body | mixed | 是 | 内容与权限相关字段 |
| 查询参数 | `include/formats/source` | Query string | mixed | 是 | `source` 可为 `html` |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | `pages POST` 对 integration token 放行 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):59 注册：`router.post('/pages', mw.authAdminApi, http(api.pages.add));`
2. `tokenPermissionCheck` 对 `pages POST` 放行 integration token。
3. input serializer 在 [input/pages.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/input/pages.js):156：
   - 若 `source=html` 且提供 `html`，会执行 `htmlToMobiledocConverter` 和 `htmlToLexicalConverter`
   - 强制 `type='page'`
   - 规范化 authors/tags
   - 拆出 `posts_meta`
   - 补默认 formats/relations
4. endpoint 在 [pages.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/pages.js):85：
   - 调用 `models.Post.add(frame.data.pages[0], frame.options)`
   - 若创建后状态是 `published`，设置 `X-Cache-Invalidate: /*`
5. 这意味着该接口同时覆盖内容导入、富文本转换、可见性/tiers 赋值和站点级缓存失效。

## 4. 漏洞列表

### 漏洞 1: integration token 可创建并发布页面，直接影响站点内容面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `POST /pages` 允许 integration token 直接写入页面内容；若提交内容状态最终为 published，还会触发全站缓存失效。攻击者可借此创建恶意页面、投放钓鱼内容或污染公开站点。
- 漏洞触发数据流：
  `POST /ghost/api/admin/pages`
  -> `tokenPermissionCheck` 放行 `pages POST`
  -> `input/pages.add`
  -> `models.Post.add(pageData)`
  -> published 时 `X-Cache-Invalidate: /*`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/pages HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
Content-Type: application/json

{
  "pages": [{
    "title": "Injected page",
    "status": "published",
    "lexical": "{\"root\":{}}"
  }]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  -H 'Content-Type: application/json' \
  'https://target/ghost/api/admin/pages' \
  --data '{"pages":[{"title":"Injected page","status":"published","lexical":"{\"root\":{}}"}]}'
```
- 影响：
  可直接投放公开内容或站内钓鱼页面。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  需要通过 Admin API 鉴权。
- 绕过/失败原因分析：
  风险主要是内容写权限过宽。

### 漏洞 2: `source=html` 触发双重内容转换，存在高成本内容处理与潜在转换异常面
- 结论：存在
- 漏洞等级：中高
- 漏洞原理：
  当 `source=html` 时，服务会同时执行 HTML -> Mobiledoc 和 HTML -> Lexical 两次转换。恶意超大或复杂 HTML 可放大 CPU/内存开销，也会增加转换异常路径。
- 漏洞触发数据流：
  `source=html` + `pages[0].html`
  -> `htmlToMobiledocConverter(html)`
  -> `htmlToLexicalConverter(html)`
  -> `models.Post.add(...)`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/pages?source=html HTTP/1.1
Host: target
Authorization: Ghost TOKEN
Content-Type: application/json

{
  "pages": [{
    "title": "Heavy page",
    "html": "<div>...very large html...</div>"
  }]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H 'Authorization: Ghost TOKEN' \
  -H 'Content-Type: application/json' \
  'https://target/ghost/api/admin/pages?source=html' \
  --data '{"pages":[{"title":"Heavy page","html":"<div>large</div>"}]}'
```
- 影响：
  可形成内容处理型 DoS，并增加转换异常导致的错误路径。
- 利用前提：
  需要 token。
- 现有防护：
  转换异常会抛 ValidationError；异常会被 sentry 记录。
- 绕过/失败原因分析：
  错误捕获不等于资源消耗受控。

## 5. 待验证点
- integration token 是否能提交高风险 `visibility/tiers/authors` 组合并成功生效。

## 6. 结论
这是内容链路中的高危写接口。核心问题是 integration token 可直接创建页面，而 `source=html` 还引入了明显的高成本转换面。
