# 接口审计报告

## 1. 审计入口
- 审计函数：`api.pages.destroy`
- 路由/URL：`DELETE /ghost/api/admin/pages/:id`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):63
  - [pages.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/pages.js):208
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | Post/Page ID | 是 | 目标 page |
| 查询参数 | `include` | Query string | string | 是 | include 校验 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | `pages DELETE` 对 integration token 放行 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):63 注册：`router.del('/pages/:id', mw.authAdminApi, http(api.pages.destroy));`
2. `tokenPermissionCheck` 对 `pages DELETE` 放行 integration token。
3. input serializer 在 [input/pages.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/input/pages.js):255：
   - 构造 `frame.options.destroyBy = {id, type:'page'}`
   - 补默认 formats/relations
4. endpoint 在 [pages.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/pages.js):208：
   - 调用 `models.Post.destroy({...frame.options, require:true})`
5. 与 bulkDestroy 相比，该接口是单对象删除，但仍会删除页面资源并触发缓存失效头。

## 4. 漏洞列表

### 漏洞 1: integration token 可删除任意单个页面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  单页面删除属于高影响内容操作，但当前 `pages DELETE` 被 integration token allowlist 放行。攻击者拿到集成 token 后可精确下线特定着陆页、帮助页或支付引导页。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/pages/:id`
  -> `tokenPermissionCheck` 放行 `pages DELETE`
  -> `input/pages.destroy` 构造 `destroyBy={id,type:'page'}`
  -> `models.Post.destroy(require:true)`
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/pages/64f0page0123456789abcde HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X DELETE \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/pages/64f0page0123456789abcde'
```
- 影响：
  可精准删除关键页面，影响内容可用性和转化路径。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  serializer 强制 `type:'page'`，避免误删 posts。
- 绕过/失败原因分析：
  资源类型隔离不能缓解单页面删除权限过宽的问题。

## 5. 待验证点
- 删除已发布页面时的缓存和路由失效行为是否会进一步放大影响面。

## 6. 结论
这是内容链路里的高影响精确删除接口。核心问题仍然是 integration token 可达。
