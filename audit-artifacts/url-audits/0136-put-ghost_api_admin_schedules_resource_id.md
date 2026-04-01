# 接口审计报告

## 1. 审计入口
- 审计函数：`api.schedules.publish`
- 路由/URL：`PUT /ghost/api/admin/schedules/:resource/:id`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):76
  - [ghost/core/core/server/api/endpoints/schedules.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/schedules.js):6
- 认证要求：`mw.authAdminApiWithUrl`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `resource` | URL path | `posts`/`pages` | 是 | 仅允许这两类 |
| 路径参数 | `id` | URL path | string | 是 | 目标资源 ID |
| 请求体 | `force` | body | boolean | 是 | 决定是否允许补发过去的定时任务 |
| 查询参数 | `token` | URL query | JWT | 是 | `authAdminApiWithUrl` 从 URL 提取 token |
| 认证上下文 | URL token | `authenticateAdminApiWithUrl` | query token | 是 | `schedules PUT` 在 integration token allowlist 中 |

## 3. 数据流分析

1. 路由使用 [ghost/core/core/server/web/api/endpoints/admin/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js) 中的 `authAdminApiWithUrl`，而不是标准 header auth。
2. `authenticateWithUrl()` 在 [ghost/core/core/server/services/auth/api-key/admin.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/api-key/admin.js):67 会从 `req.originalUrl` 的 `token` 查询参数里提取 JWT。
3. 控制器 [ghost/core/core/server/api/endpoints/schedules.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/schedules.js):6：
   - 校验 `resource` 仅为 `posts/pages`
   - 设置内部上下文 `context.internal = true`
   - 调用 `postSchedulingService.publish(resourceType, id, force, options)`
4. `postSchedulingService.publish()` 位于 [ghost/core/core/server/services/posts/post-scheduling-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/posts/post-scheduling-service.js)：
   - 读取目标 scheduled 资源
   - 依据 `published_at` 与当前时间的容差判断是否允许发布
   - 调用 `api[resourceType].edit()` 把状态改为 `published`
   - 返回前后状态并处理缓存失效

## 4. 漏洞列表

### 漏洞 1: 认证 token 放在 URL 查询参数中，存在日志、Referrer 和历史记录泄露风险
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口专门从 URL 的 `?token=` 中提取 JWT，而不是从 `Authorization` header 提取。URL token 很容易出现在代理日志、浏览器历史、监控告警、异常追踪和上游 Referrer 中，泄露概率明显高于 header。
- 漏洞触发数据流：
  `PUT /schedules/...?...token=JWT` -> `authenticateWithUrl(req.originalUrl)` -> URL 中的 token 被网关、日志和调用链捕获。
- 漏洞触发 URL 参数构造：
  ```http
  PUT /ghost/api/admin/schedules/posts/POST_ID?token=JWT HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -X PUT 'https://target/ghost/api/admin/schedules/posts/POST_ID?token=JWT' \
    -H 'Content-Type: application/json' \
    -d '{"force":true}'
  ```
- 影响：
  token 一旦泄露，攻击者可利用它提前发布定时内容。
- 利用前提：
  需要有可用的 scheduler URL token。
- 现有防护：
  JWT 有有效期和 audience 约束。
- 绕过/失败原因分析：
  问题不是 token 验证弱，而是放置位置本身不安全。

### 漏洞 2: 该接口是直接写面，可提前或强制发布 scheduled 内容，存在高影响内容完整性风险
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  一旦通过认证，接口会把目标 post/page 的状态改为 `published`。`force=true` 还能允许发布已经错过时间窗口的内容。对于泄露 token 或被盗后台凭据，这是一个高价值内容篡改入口。
- 漏洞触发数据流：
  `PUT /schedules/:resource/:id` -> `postSchedulingService.publish()` -> `api[resourceType].edit({status:'published'})` -> 内容上线。
- 漏洞触发 URL 参数构造：
  ```http
  PUT /ghost/api/admin/schedules/posts/POST_ID?token=JWT HTTP/1.1
  Host: target
  Content-Type: application/json

  {"force":true}
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X PUT 'https://target/ghost/api/admin/schedules/posts/POST_ID?token=JWT' \
    -H 'Content-Type: application/json' \
    -d '{"force":true}'
  ```
- 影响：
  可提前发布未准备好的内容或补发过期 scheduled 内容。
- 利用前提：
  需要有效 URL token 或后台权限。
- 现有防护：
  只允许 `posts/pages`；有时间窗口校验。
- 绕过/失败原因分析：
  `force` 就是显式绕过过去时间窗口限制的设计点。

### 漏洞 3: 可重复调用导致调度写面与缓存失效频繁触发，存在管理面 DoS 和内容抖动风险
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  每次成功发布都会触发缓存失效头，重复调用可能导致内容状态竞争和缓存频繁刷新。对大量 scheduled 内容批量触发时，可能带来明显的后台/前台抖动。
- 漏洞触发数据流：
  高频 `PUT /schedules/...` -> `publish()` -> `handleCacheInvalidation()` -> 设置 `X-Cache-Invalidate` -> 缓存刷新。
- 漏洞触发 URL 参数构造：
  ```http
  PUT /ghost/api/admin/schedules/pages/PAGE_ID?token=JWT HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  for id in $(cat scheduled_ids.txt); do
    curl -s -X PUT "https://target/ghost/api/admin/schedules/posts/$id?token=JWT" \
      -H 'Content-Type: application/json' \
      -d '{"force":true}' > /dev/null
  done
  ```
- 影响：
  造成内容异常上线和缓存层压力。
- 利用前提：
  需要一批可发布内容和有效凭据。
- 现有防护：
  时间容差会限制正常情况下的可发布对象。
- 绕过/失败原因分析：
  对已满足条件的内容，不需要额外绕过。

## 5. 待验证点
- 需要确认 scheduler URL token 的实际签发和分发路径。
- 需要实测重复发布同一对象时的状态机与缓存行为。

## 6. 结论
`PUT /ghost/api/admin/schedules/:resource/:id` 是明显的高危写面。最大问题不是业务逻辑本身，而是它使用 URL token 认证，显著放大了凭据泄露后的攻击面。
