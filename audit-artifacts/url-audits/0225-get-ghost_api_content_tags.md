# 接口审计报告

## 1. 审计入口
- 审计函数：`api.tagsPublic.browse`
- 路由/URL：`GET /ghost/api/content/tags`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):29
  - [tags-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tags-public.js):14
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `key` | Query string | content api secret | 是 | URL 传参 |
| 查询参数 | `include/filter/fields/limit/order/page` | Query string | mixed | 是 | 标签浏览参数 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):29 注册：`router.get('/tags', mw.authenticatePublic, http(api.tagsPublic.browse));`
2. 认证依赖 `?key=`。
3. endpoint 在 [tags-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tags-public.js):14：
   - 允许 `include=count.posts`
   - 使用缓存
   - 调用 `models.TagPublic.findPage(frame.options)`
4. 持有 content key 的调用方可枚举全部公开标签及文章数量。

## 4. 漏洞列表

### 漏洞 1: key 泄露后可批量枚举标签及内容规模
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `/content/tags` 支持 `include=count.posts`，使攻击者在拿到 content key 后不仅能列出标签，还能看到每个标签的内容规模。
- 漏洞触发数据流：
  `GET /ghost/api/content/tags?include=count.posts&key=...`
  -> `authenticateContentApiKey`
  -> `api.tagsPublic.browse`
  -> `models.TagPublic.findPage`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/tags?include=count.posts&key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/tags?include=count.posts&key=CONTENT_KEY'
```
- 影响：
  可公开枚举标签体系和内容规模。
- 利用前提：
  需要有效 content key。
- 现有防护：
  include 白名单。
- 绕过/失败原因分析：
  白名单不降低枚举价值。

### 漏洞 2: `?key=` 仍是主要凭据泄露面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  与其它 content API 相同，key 放在 URL 中，容易在日志、历史和前端请求痕迹中泄露。
- 漏洞触发数据流：
  `req.query.key`
  -> `authenticateContentApiKey`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/tags?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/tags?key=CONTENT_KEY'
```
- 影响：
  泄露的 key 可横向复用。
- 利用前提：
  key 被动暴露。
- 现有防护：
  brute-force limit。
- 绕过/失败原因分析：
  风险不依赖猜解。

## 5. 待验证点
- tags public cache 的默认行为与缓存键是否包含 key。

## 6. 结论
该接口主要风险是标签体系枚举与 URL 型 content key 泄露。
