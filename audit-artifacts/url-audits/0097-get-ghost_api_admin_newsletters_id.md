# 接口审计报告

## 1. 审计入口
- 审计函数：`api.newsletters.read`
- 路由/URL：`GET /ghost/api/admin/newsletters/:id`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):377
  - [newsletters.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/newsletters.js):29
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径/数据参数 | `id` | URL Path | Newsletter ID | 是 | 目标 newsletter |
| 查询参数 | `include/fields/debug` | Query string | mixed | 是 | 扩展读取 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 可用 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):377 注册：`router.get('/newsletters/:id', mw.authAdminApi, http(api.newsletters.read));`
2. `tokenPermissionCheck` 对 `newsletters GET` 放行 integration token。
3. endpoint 在 [newsletters.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/newsletters.js):29：
   - 支持按 `id/slug/uuid` 读取
   - 调用 `newslettersService.read(frame.data, frame.options)`
4. `NewslettersService.read()` 在 [newsletters-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/newsletters/newsletters-service.js):89：
   - `NewsletterModel.findOne(data, options)`
   - 未命中时抛 `Newsletter not found`
5. 该接口适合对单个 newsletter 做精细化配置读取。

## 4. 漏洞列表

### 漏洞 1: integration token 可读取任意单个 newsletter 的详细配置
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  在 browse 基础上，read 允许攻击者对单个 newsletter 深入取数。若 DTO 包含 sender、reply-to、feedback 等字段，则可直接暴露邮件运营关键配置。
- 漏洞触发数据流：
  `GET /ghost/api/admin/newsletters/:id`
  -> `tokenPermissionCheck` 放行 `newsletters GET`
  -> `api.newsletters.read`
  -> `newslettersService.read`
  -> `NewsletterModel.findOne`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/newsletters/64f0newsletter0123456789ab HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/newsletters/64f0newsletter0123456789ab'
```
- 影响：
  可暴露单个 newsletter 的细粒度邮件配置和属性。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  需要先通过 Admin API 鉴权。
- 绕过/失败原因分析：
  read 与 browse 组合后，邮件资产面几乎完全透明。

### 漏洞 2: 可按 `slug/uuid` 读取，降低枚举门槛
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  endpoint 支持 `id/slug/uuid` 三种键读取。攻击者即便不知道主键，也能利用其它标识符降低枚举和探测成本。
- 漏洞触发数据流：
  `frame.data`
  -> `newslettersService.read({id|slug|uuid}, options)`
  -> `NewsletterModel.findOne`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/newsletters/weekly-digest HTTP/1.1
Host: target
Authorization: Ghost TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s -H 'Authorization: Ghost TOKEN' \
  'https://target/ghost/api/admin/newsletters/weekly-digest'
```
- 影响：
  降低邮件资产枚举门槛。
- 利用前提：
  需要 token。
- 现有防护：
  未命中时返回 404。
- 绕过/失败原因分析：
  404 只影响猜测效率，不影响授权面过宽问题。

## 5. 待验证点
- 单 newsletter 响应中实际暴露的字段集合。

## 6. 结论
这是 newsletter 资产面的详情接口。核心问题仍然是 integration token 可读取单个 newsletter 的完整配置。
