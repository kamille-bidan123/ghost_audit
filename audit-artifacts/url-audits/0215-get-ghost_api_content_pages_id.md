# 接口审计报告

## 1. 审计入口
- 审计函数：`api.pagesPublic.read`
- 路由/URL：`GET /ghost/api/content/pages/:id`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):20
  - [pages-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/pages-public.js):57
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | page id | 是 | 目标页面 |
| 查询参数 | `key` | Query string | content api secret | 是 | URL 传参 |
| 查询参数 | `include/fields/formats/absolute_urls` | Query string | mixed | 是 | 单页读取 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):20 注册：`router.get('/pages/:id', mw.authenticatePublic, http(api.pagesPublic.read));`
2. 认证仍依赖 `?key=`。
3. endpoint 在 [pages-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/pages-public.js):57：
   - 支持按 `id/slug/uuid` 读取
   - `formats` 与 `include` 仍可控
   - 调用 `models.Post.findOne(frame.data, options)`
4. 单页读取允许对指定页面做精确内容提取。

## 4. 漏洞列表

### 漏洞 1: `?key=` 仍是主要凭据泄露面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  单页详情接口常被前端直接请求，URL 中的 content key 更容易被动暴露。
- 漏洞触发数据流：
  `GET /ghost/api/content/pages/:id?key=...`
  -> `authenticateContentApiKey`
  -> `models.Post.findOne`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/pages/64f0page?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/pages/64f0page?key=CONTENT_KEY'
```
- 影响：
  key 泄露可导致整个 content API 面被读取。
- 利用前提：
  key 出现在 URL 生态。
- 现有防护：
  brute-force limit。
- 绕过/失败原因分析：
  主要是被动泄露风险。

### 漏洞 2: 单页详情有助于精确内容镜像和关联枚举
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  拿到 key 后，攻击者可逐页拉取指定页面及其 tags/authors/tiers，形成精确内容镜像。
- 漏洞触发数据流：
  `GET /ghost/api/content/pages/:id?...`
  -> `api.pagesPublic.read`
  -> `models.Post.findOne`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/pages/64f0page?include=tags,authors,tiers&key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/pages/64f0page?include=tags,authors,tiers&key=CONTENT_KEY'
```
- 影响：
  可对高价值页面做精确内容与元数据提取。
- 利用前提：
  需要有效 content key。
- 现有防护：
  include 有白名单。
- 绕过/失败原因分析：
  白名单不降低公开对象的被枚举能力。

## 5. 待验证点
- 单页 read 返回的默认 formats 和字段集。

## 6. 结论
该接口风险集中在 key 泄露与单页精确内容镜像。
