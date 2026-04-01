# 接口审计报告

## 1. 审计入口
- 审计函数：`api.tagsPublic.read`
- 路由/URL：`GET /ghost/api/content/tags/:id`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):30
  - [tags-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tags-public.js):38
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | tag id | 是 | 目标标签 |
| 查询参数 | `key` | Query string | content api secret | 是 | URL 传参 |
| 查询参数 | `include/filter/fields` | Query string | mixed | 是 | 单标签读取 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):30 注册：`router.get('/tags/:id', mw.authenticatePublic, http(api.tagsPublic.read));`
2. 认证依赖 `?key=`。
3. endpoint 在 [tags-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tags-public.js):38：
   - 支持 `id/slug/visibility` 读取
   - 调用 `models.TagPublic.findOne(frame.data, frame.options)`
4. 持有 content key 的调用方可以精确读取单个标签对象。

## 4. 漏洞列表

### 漏洞 1: 单标签详情接口有助于精确分类资产侦察
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  一旦拿到 content key，攻击者可按标签 ID 或其它选择器逐个提取标签详情，结合 browse/search-index 形成完整分类结构图谱。
- 漏洞触发数据流：
  `GET /ghost/api/content/tags/:id?key=...`
  -> `api.tagsPublic.read`
  -> `models.TagPublic.findOne`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/tags/64f0tag?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/tags/64f0tag?key=CONTENT_KEY'
```
- 影响：
  可对单个标签做精细化侦察。
- 利用前提：
  需要有效 content key。
- 现有防护：
  不存在则 404。
- 绕过/失败原因分析：
  结合 browse 后枚举难度较低。

### 漏洞 2: `?key=` 继续构成主要凭据泄露风险
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  标签详情请求同样会把 key 暴露在 URL 中，形成被动泄露面。
- 漏洞触发数据流：
  request URL with `key`
  -> `authenticateContentApiKey`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/tags/64f0tag?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/tags/64f0tag?key=CONTENT_KEY'
```
- 影响：
  泄露 key 后可横向读取整个 content API。
- 利用前提：
  key 被 URL 生态记录。
- 现有防护：
  brute-force limit。
- 绕过/失败原因分析：
  主要是被动泄露而非暴力破解。

## 5. 待验证点
- `visibility` 作为 read selector 的实际可用性与范围。

## 6. 结论
该接口主要问题是单标签精确枚举与 URL 型 content key 泄露。
