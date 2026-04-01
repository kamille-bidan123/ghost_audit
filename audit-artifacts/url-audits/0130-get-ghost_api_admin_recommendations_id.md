# 接口审计报告

## 1. 审计入口
- 审计函数：`api.recommendations.read`
- 路由/URL：`GET /ghost/api/admin/recommendations/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):387
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | 后台 token |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 路径参数 | `id` | `frame.options.id` | 字符串 | 是 | recommendation 主键 |

## 3. 数据流分析
1. 路由定义位于 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):387：
   `router.get('/recommendations/:id', mw.authAdminApi, http(api.recommendations.read));`
2. 请求先经过 `mw.authAdminApi`，完成 admin 身份认证、授权、CORS、host redirect 和 token allowlist 检查。
3. endpoint 位于 [recommendations.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/recommendations.js):27，调用 `recommendations.controller.read(frame)`。
4. `RecommendationController.read` 位于 [recommendation-controller.ts](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/recommendations/service/recommendation-controller.ts):34：
   - 使用 `UnsafeData(frame.options).key('id').string` 提取路径参数
   - 调用 `this.service.readRecommendation(id)`
5. `RecommendationService.readRecommendation` 位于 [recommendation-service.ts](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/recommendations/service/recommendation-service.ts):102：
   - `repository.getById(id)`
   - 不存在则抛 `NotFoundError`
   - 存在则返回 `recommendation.plain`
6. 整个请求路径中没有触发：
   - `recommendationMetadataService.fetch`
   - `oembedService.fetchOembedDataFromUrl`
   - `externalRequest`
   - `sendMentionToRecommendation`
7. 因此该接口本质上是一个受认证保护的按 ID 读取接口。

## 4. 漏洞列表

### 漏洞 1: 推荐对象按 ID 直接读取，存在对象枚举与业务敏感信息读取面
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  接口按可控 `id` 直接读取 recommendation。若 recommendation 中包含内部运营使用的目标 URL、图标、摘要或其他业务信息，则持有后台只读身份者可顺序枚举对象并读取全部内容。这不是典型 IDOR，因为后台鉴权存在，但仍属于后台最小权限边界问题。
- 漏洞触发数据流：
  `GET /ghost/api/admin/recommendations/:id` -> `RecommendationController.read()` -> `RecommendationService.readRecommendation(id)` -> `repository.getById(id)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/recommendations/<id> HTTP/1.1
Host: example.com
Authorization: Ghost <valid-admin-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <valid-admin-token>' \
  https://example.com/ghost/api/admin/recommendations/<id>
```
- 影响：
  主要是 recommendation 数据可被后台低权限身份读取和枚举。
- 利用前提：
  需要后台有效身份。
- 现有防护：
  `mw.authAdminApi`
- 绕过/失败原因分析：
  该风险不构成未授权读取，前提是 recommendation 对象本身被视为敏感。

## 5. 待验证点
- 需要确认 recommendation 读取是否应对不同后台角色做更细粒度授权。
- 需要检查 recommendation ID 是否可预测或可批量枚举。
- 需要确认返回字段是否会被管理前端不安全渲染。

## 6. 结论
该接口本身没有外联、SSRF、开放重定向或注入行为。风险较低，主要是标准后台对象读取接口的最小权限问题。
