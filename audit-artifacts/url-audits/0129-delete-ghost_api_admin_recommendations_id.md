# 接口审计报告

## 1. 审计入口
- 审计函数：`api.recommendations.destroy`
- 路由/URL：`DELETE /ghost/api/admin/recommendations/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):391
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | 后台 token |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 路径参数 | `id` | `frame.options.id` | 字符串 | 是 | recommendation 主键 |

## 3. 数据流分析
1. 路由定义位于 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):391：
   `router.del('/recommendations/:id', mw.authAdminApi, http(api.recommendations.destroy));`
2. 请求先经过 `mw.authAdminApi` 完成后台认证、授权和中间件处理。
3. endpoint 定义见 [recommendations.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/recommendations.js):78，调用 `recommendations.controller.destroy(frame)`。
4. `RecommendationController.destroy` 位于 [recommendation-controller.ts](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/recommendations/service/recommendation-controller.ts):105：
   - 用 `UnsafeData(frame.options).key('id').string` 读取路径参数
   - 调用 `this.service.deleteRecommendation(id)`
5. `RecommendationService.deleteRecommendation()` 位于 [recommendation-service.ts](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/recommendations/service/recommendation-service.ts):219：
   - 通过 `repository.getById(id)` 读取已有 recommendation
   - 标记删除并保存
   - 更新 well-known recommendation 文件
   - 更新 enabled setting
   - 调用 `this.sendMentionToRecommendation(existing)`
6. `sendMentionToRecommendation(existing)` 会把“已存在 recommendation 的 URL”交给 `mentionSendingService.sendAll()`，见 [recommendation-service.ts](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/recommendations/service/recommendation-service.ts):93。
7. `MentionSendingService.sendAll()` 与 `MentionDiscoveryService.getEndpoint()` 的外联路径见：
   - [mention-sending-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/mentions/mention-sending-service.js):146
   - [mention-discovery-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/mentions/mention-discovery-service.js):12
8. 也就是说，删除 recommendation 时会再次对该 recommendation 的目标 URL 做外联 discovery，并可能向其 endpoint 发送 webmention 通知。

## 4. 漏洞列表

### 漏洞 1: 删除 recommendation 会对已存储目标 URL 再次触发外联请求
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  即使删除操作本身只接收一个 `id`，它仍然会取出数据库中的目标 `recommendation.url`，并在删除后调用 `sendMentionToRecommendation(existing)`。因此，只要攻击者之前能植入恶意 recommendation URL，删除动作也会再次触发服务端对该 URL 的请求。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/recommendations/:id` -> `RecommendationController.destroy()` -> `RecommendationService.deleteRecommendation(id)` -> `repository.getById(id)` -> 取出已存储 `recommendation.url` -> `sendMentionToRecommendation(existing)` -> `MentionDiscoveryService.getEndpoint(target)` -> `externalRequest(target.href)`
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/recommendations/<id> HTTP/1.1
Host: example.com
Authorization: Ghost <valid-admin-token>
```
- 漏洞利用脚本或命令行：
前置：先创建一条指向攻击者站点的 recommendation。
```bash
curl -X DELETE \
  -H 'Authorization: Ghost <valid-admin-token>' \
  https://example.com/ghost/api/admin/recommendations/<id>
```
- 影响：
  删除动作可被用作再次触发对恶意 URL 的服务端外联，构成持久化的 SSRF/探测面。
- 利用前提：
  攻击者此前已能创建或诱导管理员创建恶意 recommendation。
- 现有防护：
  仍依赖 `request-external` 的 SSRF 防护。
- 绕过/失败原因分析：
  如果恶意 recommendation 无法被创建，或其 URL 已被清理，则该风险无法利用。

### 漏洞 2: recommendation 删除触发的 webmention 发送属于隐式副作用，容易被低估
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  从 API 语义看，`DELETE /recommendations/:id` 是一个删除接口，但实际还带有对外网络交互副作用。对于调用方、审计者和运维来说，这种“删除即出网”容易被忽视，可能导致：
  - 审计遗漏
  - 变更期间意外对外流量
  - 被用于触发第三方回调观测
- 漏洞触发数据流：
  `destroy` -> `deleteRecommendation` -> `sendMentionToRecommendation`
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/recommendations/<id> HTTP/1.1
Host: example.com
Authorization: Ghost <valid-admin-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X DELETE \
  -H 'Authorization: Ghost <valid-admin-token>' \
  https://example.com/ghost/api/admin/recommendations/<id>
```
- 影响：
  主要是副作用型安全与运维风险，而非直接的权限突破。
- 利用前提：
  recommendation 的目标 URL 为外部地址。
- 现有防护：
  外联链路依赖 `request-external`。
- 绕过/失败原因分析：
  即使 endpoint 未发现，第一跳 discovery 请求仍可能发生。

## 5. 待验证点
- 需要验证删除接口触发的外联请求是否有重试、队列或异步任务持久化机制，避免重复触发。
- 需要验证 recommendation URL 是否允许内部站点同源、特殊协议或异常主机表示。
- 需要结合新增 recommendation 接口一起看，判断是否可形成“创建-删除”循环触发的出站请求放大。

## 6. 结论
这个删除接口本身不接收 URL，但会消费数据库中已存储的 recommendation URL 并再次触发 webmention discovery/发送，因此仍属于间接的外联高风险接口。它的风险不是来自路径参数 `id`，而是来自删除动作附带的网络副作用。
