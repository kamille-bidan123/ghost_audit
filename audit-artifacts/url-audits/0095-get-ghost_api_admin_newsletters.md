# 接口审计报告

## 1. 审计入口
- 审计函数：`api.newsletters.browse`
- 路由/URL：`GET /ghost/api/admin/newsletters`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):376
  - [newsletters.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/newsletters.js):5
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `include` | Query string | string | 是 | 可含 `count.posts/count.members/count.active_members` |
| 查询参数 | `filter/fields/limit/order/page` | Query string | mixed | 是 | 浏览参数 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 可用 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):376 注册：`router.get('/newsletters', mw.authAdminApi, http(api.newsletters.browse));`
2. `tokenPermissionCheck` 对 `newsletters GET` 放行 integration token。
3. endpoint 在 [newsletters.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/newsletters.js):5：
   - 允许 `include` 和过滤/分页参数
   - 调用 `newslettersService.browse(frame.options)`
4. `NewslettersService.browse()` 在 [newsletters-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/newsletters/newsletters-service.js):106：
   - 直接调用 `NewsletterModel.findPage(options)`
5. 该接口可返回 newsletter 配置及成员/帖子统计。

## 4. 漏洞列表

### 漏洞 1: integration token 可枚举全部 newsletters 及成员/内容规模
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  newsletters 是邮件触达和成员分层的核心配置对象，但 `newsletters GET` 被 integration token allowlist 放行。攻击者可借此枚举全部 newsletter，并结合 `count.*` include 获取订阅成员和内容规模。
- 漏洞触发数据流：
  `GET /ghost/api/admin/newsletters?include=count.members,count.posts`
  -> `tokenPermissionCheck` 放行 `newsletters GET`
  -> `api.newsletters.browse`
  -> `newslettersService.browse`
  -> `NewsletterModel.findPage(options)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/newsletters?include=count.members,count.posts HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/newsletters?include=count.members,count.posts'
```
- 影响：
  可泄露邮件资产、成员规模和内容投递结构。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  `include` 范围有白名单。
- 绕过/失败原因分析：
  白名单限制的是字段集合，不是访问权限。

### 漏洞 2: newsletter 列表可作为邮件链路侦察入口
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  通过 browse 接口，攻击者可识别哪些 newsletter 活跃、规模多大，从而决定优先攻击哪些邮件或内容链路。
- 漏洞触发数据流：
  request
  -> `newslettersService.browse`
  -> response with counts/config
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/newsletters?include=count.active_members HTTP/1.1
Host: target
Authorization: Ghost TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s -H 'Authorization: Ghost TOKEN' \
  'https://target/ghost/api/admin/newsletters?include=count.active_members' | jq
```
- 影响：
  降低邮件资产侦察成本。
- 利用前提：
  需要 token。
- 现有防护：
  无更细粒度最小化返回。
- 绕过/失败原因分析：
  风险主要来自配置和统计同时可见。

## 5. 待验证点
- browse 返回的 newsletter 字段中是否包含 sender 配置等更敏感邮件属性。

## 6. 结论
这是邮件资产面的关键读接口。主要问题是 integration token 可枚举 newsletters 及其统计信息。
