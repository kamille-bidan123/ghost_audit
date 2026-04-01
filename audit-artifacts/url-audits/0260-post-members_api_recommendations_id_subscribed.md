# 接口审计报告

## 1. 审计入口
- 审计函数：`api.recommendationsPublic.trackSubscribed`
- 路由/URL：`POST /members/api/recommendations/:id/subscribed`
- 文件位置：[app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):149
- 认证要求：`middleware.loadMemberSession`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `frame.options.id` | 字符串 | 是 | recommendation 标识 |
| Cookie | 成员会话 | `middleware.loadMemberSession` | Cookie | 是 | 本接口实际要求存在有效成员 |
| 请求头 | `Origin` / `Referer` | 浏览器环境 | URL | 是 | 影响跨站调用上下文 |

## 3. 数据流分析
1. 路由定义位于 [app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):149：
   `membersApp.post('/api/recommendations/:id/subscribed', middleware.loadMemberSession, http(api.recommendationsPublic.trackSubscribed));`
2. 中间件 `middleware.loadMemberSession` 会尝试把成员身份写入请求上下文。
3. endpoint 位于 [recommendations-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/recommendations-public.js)：
   - 声明必填 `options.id`
   - 调用 `recommendations.controller.trackSubscribed(frame)`
4. `RecommendationController.trackSubscribed()` 位于 [recommendation-controller.ts](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/recommendations/service/recommendation-controller.ts)：
   - 调用 `#authMember(frame)` 强制要求 `context.member.id`
   - 读取路径参数 `id`
   - 调用 `service.trackSubscribed({id, memberId: member.id})`
5. `RecommendationService.trackSubscribed()` 位于 [recommendation-service.ts](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/recommendations/service/recommendation-service.ts)：
   - 创建 `SubscribeEvent`
   - 直接保存到 `subscribeEventRepository`
6. 当前请求路径不涉及任何第三方 API、webhook 或外部 URL 请求。
7. 因此它本质上是“成员态订阅来源统计接口”，不是外联抓取接口。

## 4. 漏洞列表

### 漏洞 1: 已登录成员可对任意 recommendation `id` 伪造订阅事件，污染归因统计
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口要求成员登录，但从当前调用链看，并未先验证“这个成员是否确实经由该 recommendation 完成订阅”或“该 recommendation 是否存在且允许被记账”。因此，任何已登录成员都可以主动向任意 `id` 提交 `subscribed` 事件，篡改 recommendation 的订阅归因数据。
- 漏洞触发数据流：
  `POST /members/api/recommendations/:id/subscribed` -> `loadMemberSession` -> `RecommendationController.trackSubscribed()` -> `#authMember()` -> `RecommendationService.trackSubscribed()` -> `subscribeEventRepository.save()`
- 漏洞触发 URL 参数构造：
```http
POST /members/api/recommendations/<id>/subscribed HTTP/1.1
Host: example.com
Cookie: members-ssr=...
```
- 漏洞利用脚本或命令行：
```bash
curl -X POST \
  -b 'members-ssr=<valid-member-session-cookie>' \
  https://example.com/members/api/recommendations/<id>/subscribed
```
- 影响：
  影响 recommendation 订阅归因、增长分析与运营判断。
- 利用前提：
  需要一个有效的成员会话。
- 现有防护：
  必须存在成员身份，匿名请求会失败。
- 绕过/失败原因分析：
  当前代码路径未体现“事件真实性”校验，因此核心风险在业务完整性，而不是认证缺失。

### 漏洞 2: 未看到 recommendation 存在性或去重控制，可能产生重复/无效订阅事件
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  已审代码中，`trackSubscribed()` 直接保存事件，没有显式检查 recommendation 是否存在，也没有展示“同一 member 对同一 recommendation 的重复提交”去重逻辑。如果底层仓储未约束，攻击者可重复提交或向不存在的 ID 写入事件。
- 漏洞触发数据流：
  可控 `id` + 已登录成员 -> `trackSubscribed()` -> `subscribeEventRepository.save()`
- 漏洞触发 URL 参数构造：
```http
POST /members/api/recommendations/not-a-real-id/subscribed HTTP/1.1
Host: example.com
Cookie: members-ssr=...
```
- 漏洞利用脚本或命令行：
```bash
for i in $(seq 1 20); do
  curl -s -X POST \
    -b 'members-ssr=<valid-member-session-cookie>' \
    https://example.com/members/api/recommendations/<id>/subscribed >/dev/null
done
```
- 影响：
  主要是统计重复和数据噪音。
- 利用前提：
  需要成员会话。
- 现有防护：
  当前代码路径未体现。
- 绕过/失败原因分析：
  若底层 repository 对 `(memberId, recommendationId)` 有唯一约束，则此问题会显著收敛。

## 5. 待验证点
- 需要检查 `SubscribeEvent.create` 与 `subscribeEventRepository` 的约束，确认是否做 recommendation 存在校验与去重。
- 需要验证前端是否仅在真实 one-click subscribe 流程结束后才调用此接口。
- 需要确认接口是否存在额外的 CSRF/来源限制。

## 6. 结论
这个接口不出网，主要风险是成员态业务事件可以被主动伪造，从而污染 recommendation 订阅归因数据。相较 SSRF，这里更像统计与业务完整性问题。
