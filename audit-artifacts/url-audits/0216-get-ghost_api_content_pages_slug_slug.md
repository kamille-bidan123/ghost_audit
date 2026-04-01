# 接口审计报告

## 1. 审计入口
- 审计函数：`api.pagesPublic.read`
- 路由/URL：`GET /ghost/api/content/pages/slug/:slug`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):21
  - [pages-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/pages-public.js):57
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `slug` | URL Path | string | 是 | 页面 slug |
| 查询参数 | `key` | Query string | content api secret | 是 | URL 传参 |
| 查询参数 | `include/fields/formats` | Query string | mixed | 是 | 单页读取 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):21 注册：`router.get('/pages/slug/:slug', mw.authenticatePublic, http(api.pagesPublic.read));`
2. 该路由与 `pages/:id` 共用同一个 read handler。
3. slug 常常可从公开 URL 直接收集，因此拿到 content key 后可按 slug 低成本拉取页面详情。

## 4. 漏洞列表

### 漏洞 1: slug 路由降低页面内容枚举门槛
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  与 ID 相比，slug 可以直接从公开站点页面链接推断。攻击者获取 key 后，无需先枚举内部 ID 即可按 slug 拉取页面内容。
- 漏洞触发数据流：
  `GET /ghost/api/content/pages/slug/:slug?key=...`
  -> `api.pagesPublic.read`
  -> `models.Post.findOne({slug}, options)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/pages/slug/about?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/pages/slug/about?key=CONTENT_KEY'
```
- 影响：
  使页面内容枚举更低成本。
- 利用前提：
  需要有效 content key。
- 现有防护：
  仍需 content key。
- 绕过/失败原因分析：
  公开 slug 会天然降低枚举难度。

### 漏洞 2: `?key=` 仍是凭据泄露主面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  与其它 content 路由相同，key 放在 URL 中，仍有浏览器、日志和监控层的被动泄露风险。
- 漏洞触发数据流：
  request URL with `key`
  -> `authenticateContentApiKey`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/pages/slug/about?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/pages/slug/about?key=CONTENT_KEY'
```
- 影响：
  泄露的 key 可被横向复用。
- 利用前提：
  key 被 URL 生态泄露。
- 现有防护：
  brute-force limit。
- 绕过/失败原因分析：
  不是暴力破解问题。

## 5. 待验证点
- 页面 slug 是否始终与公开 URL 完全一致。

## 6. 结论
该接口主要问题是 slug 降低页面枚举门槛，并叠加 `?key=` 凭据泄露面。
