# 接口审计报告

## 1. 审计入口
- 审计函数：`api.pages.browse`
- 路由/URL：`GET /ghost/api/admin/pages`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):56
  - [pages.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/pages.js):13
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `include/filter/fields/formats/limit/order/page/debug/absolute_urls` | Query string | mixed | 是 | 页面浏览参数 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | `pages GET` 对 integration token 放行 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):56 注册：`router.get('/pages', mw.authAdminApi, http(api.pages.browse));`
2. `tokenPermissionCheck` 对 `pages GET` 放行 integration token。
3. input serializer 在 [input/pages.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/input/pages.js):123：
   - 强制追加 `type:page`
   - Admin API 下补默认 `formats=mobiledoc,lexical`
   - 补默认 relations：`tags/authors/tiers/count.signups/count.paid_conversions`
   - 补 `status:[draft,published,scheduled]`
4. endpoint 在 [pages.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/pages.js):13：
   - 调用 `models.Post.findPage(frame.options)`
5. 该接口对 integration token 返回的不仅是页面列表，还可能包含完整 lexical/mobiledoc 内容、作者、tiers 及转化统计。

## 4. 漏洞列表

### 漏洞 1: integration token 可读取完整页面内容与转化统计
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `GET /pages` 会在 Admin API 下默认返回 `mobiledoc,lexical` 以及作者、tiers、转化统计等关联数据。泄露的 integration token 因此可以批量导出页面内容与商业转化信息。
- 漏洞触发数据流：
  `GET /ghost/api/admin/pages`
  -> `tokenPermissionCheck` 放行 `pages GET`
  -> `input/pages.browse` 强制 `type:page` + 默认 formats/relations
  -> `models.Post.findPage`
  -> 返回 pages + rich content + counts
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/pages?limit=all HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/pages?limit=all'
```
- 影响：
  可批量泄露页面内容、作者关系、可见性和转化统计，是高价值内容与经营数据泄露面。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  serializer 限制为 `type:page`，不会跨到 posts。
- 绕过/失败原因分析：
  仅限制资源类型，不限制敏感字段范围。

### 漏洞 2: browse 默认返回富内容字段，扩大数据外泄和响应开销
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  Admin API 默认 `formats=mobiledoc,lexical`，意味着页面浏览接口可能返回较大的富内容 JSON。对攻击者来说，这既提高了数据收集效率，也增加了响应/序列化成本。
- 漏洞触发数据流：
  no explicit `formats`
  -> `input/pages.browse` `defaultFormat(frame)`
  -> `models.Post.findPage`
  -> response includes lexical/mobiledoc
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/pages?limit=50 HTTP/1.1
Host: target
Authorization: Ghost TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s -H 'Authorization: Ghost TOKEN' \
  'https://target/ghost/api/admin/pages?limit=50' >/tmp/pages.json
```
- 影响：
  提高批量数据外泄效率，并形成较大的响应处理开销。
- 利用前提：
  需要 token。
- 现有防护：
  可通过 `fields/formats` 主动收缩，但默认并未收缩。
- 绕过/失败原因分析：
  默认行为本身已经偏向高数据量。

## 5. 待验证点
- `limit=all` 在该接口上的真实上限。

## 6. 结论
这是内容链路里的高价值读接口。核心问题是 integration token 可读取完整页面内容和转化统计。
