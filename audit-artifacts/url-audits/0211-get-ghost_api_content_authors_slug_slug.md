# 接口审计报告

## 1. 审计入口
- 审计函数：`api.authorsPublic.read`
- 路由/URL：`GET /ghost/api/content/authors/slug/:slug`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):26
  - [authors-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/authors-public.js):48
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `slug` | URL Path | string | 是 | 作者 slug |
| 查询参数 | `key` | Query string | content api secret | 是 | URL 传参 |
| 查询参数 | `include/fields/filter` | Query string | mixed | 是 | 扩展读取 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):26 注册：`router.get('/authors/slug/:slug', mw.authenticatePublic, http(api.authorsPublic.read));`
2. 底层 handler 与 `authors/:id` 共用 [authors-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/authors-public.js):48 的 `read`。
3. 通过 slug 读取降低了对内部 ID 的依赖；常见公开站点 slug 容易从前台页面直接收集。
4. 认证仍依赖 `req.query.key`。

## 4. 漏洞列表

### 漏洞 1: slug 路由降低作者枚举门槛
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  相比 ID，slug 更容易从公开页面推断。攻击者拿到 content key 后，无需先枚举内部 ID，就能直接按 slug 拉取作者详情。
- 漏洞触发数据流：
  `GET /ghost/api/content/authors/slug/:slug?key=...`
  -> `api.authorsPublic.read`
  -> `models.Author.findOne({slug}, options)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/authors/slug/jane-doe?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/authors/slug/jane-doe?key=CONTENT_KEY'
```
- 影响：
  使作者详情枚举更简单、更低噪声。
- 利用前提：
  需要有效 content key。
- 现有防护：
  仍有 content key 认证要求。
- 绕过/失败原因分析：
  公开 slug 天然降低识别难度。

### 漏洞 2: `?key=` 仍是主要凭据泄露面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  与其它 content API 一样，该接口把 key 放在 URL 中，凭据被动泄露风险不变。
- 漏洞触发数据流：
  `GET ...?key=...`
  -> `authenticateContentApiKey`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/authors/slug/jane-doe?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/authors/slug/jane-doe?key=CONTENT_KEY'
```
- 影响：
  泄露的 key 可被横向复用到所有 content endpoints。
- 利用前提：
  key 暴露于 URL 生态。
- 现有防护：
  brute-force limit。
- 绕过/失败原因分析：
  风险不依赖暴力破解。

## 5. 待验证点
- slug 路由是否会返回与 ID 路由完全一致的字段集。

## 6. 结论
该接口主要问题是 slug 降低枚举成本，叠加 `?key=` 凭据泄露面。
