# 接口审计报告

## 1. 审计入口
- 审计函数：`api.webhooks.destroy`
- 路由/URL：`DELETE /ghost/api/admin/webhooks/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):342
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | 后台 token |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 路径参数 | `id` | `frame.options.id` | 字符串 | 是 | webhook 主键 |
| 集成上下文 | `context.integration.id` | `mw.authAdminApi` 生成 | 标识符 | 间接可控 | integration 模式下用于归属校验 |

## 3. 数据流分析
1. 路由定义位于 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):342：
   `router.del('/webhooks/:id', mw.authAdminApi, http(api.webhooks.destroy));`
2. 请求首先经过 `mw.authAdminApi` 完成后台鉴权。
3. endpoint 位于 [webhooks.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/webhooks.js)：
   - 声明必填 `options.id`
   - 在 `permissions.before` 中，如果是 integration 上下文，会先读取现有 webhook 并校验 `integration_id` 是否匹配
4. 核心删除逻辑为：
   `models.Webhook.destroy({...frame.options, require: true});`
5. 该接口在当前请求路径中不会调用 `WebhookTrigger.trigger()`，也不会主动请求已保存的 `target_url`。
6. 真正的外联请求发生在 webhook 存在且后续业务事件触发时，由 [webhook-trigger.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/webhooks/webhook-trigger.js) 负责向 `target_url` 发 POST。
7. 因此这个删除接口的行为是“移除一个潜在外联目标”，而不是“触发一次外联”。

## 4. 漏洞列表

### 未发现当前请求路径中的可确认外联类漏洞
- 结论：未发现
- 漏洞等级：无
- 说明：
  就本接口自身而言，`DELETE /ghost/api/admin/webhooks/:id` 只做归属校验和删除，不会触发对 `target_url` 的服务端访问。与新增/编辑 webhook 不同，它是收缩攻击面的动作，而不是新增或执行外联目标的动作。

### 漏洞 1: 删除能力可被滥用于移除安全集成或内部 webhook，形成业务可用性风险
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  虽然删除不会直接造成 SSRF，但如果攻击者已获得具备 webhook 删除权限的后台身份，可以删除合法 webhook，包括内部集成依赖的回调项，造成安全监控、同步链路或 ActivityPub 相关能力失效。这更接近权限滥用/可用性风险，而不是外联输入漏洞。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/webhooks/:id` -> `permissions.before` 归属校验 -> `models.Webhook.destroy()`
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/webhooks/<id> HTTP/1.1
Host: example.com
Authorization: Ghost <valid-admin-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -X DELETE \
  -H 'Authorization: Ghost <valid-admin-token>' \
  https://example.com/ghost/api/admin/webhooks/<id>
```
- 影响：
  可导致合法事件通知链路中断。
- 利用前提：
  需要具备删除 webhook 的后台权限。
- 现有防护：
  integration 模式下有 `integration_id` 归属校验。
- 绕过/失败原因分析：
  session 管理后台用户在当前代码路径中不受 integration 归属限制，是否构成风险取决于 Ghost 的角色权限设计。

## 5. 待验证点
- 需要确认后台 session 用户的最小权限模型，判断哪些角色可删除 webhook。
- 需要验证系统关键内部 webhook 是否也通过这一通用表管理，以及被删后的恢复机制。

## 6. 结论
这个接口本身不是外联触发点，也没有直接的 SSRF/开放重定向问题。相反，它会删除一个已有外联目标。当前更现实的风险是后台权限被滥用后移除合法 webhook，造成集成与通知链路中断。
