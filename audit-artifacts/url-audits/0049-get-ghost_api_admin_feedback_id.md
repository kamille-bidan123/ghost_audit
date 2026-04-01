# 接口审计报告

## 1. 审计入口
- 审计函数：`api.feedbackMembers.browse`
- 路由/URL：`GET /ghost/api/admin/feedback/:id`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):397
  - [feedback-members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/feedback-members.js):6
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `frame.data.id` | post id | 是 | 目标 post |
| 查询参数 | `limit` | `frame.options.limit` | int | 是 | 分页 |
| 查询参数 | `page` | `frame.options.page` | int | 是 | 分页 |
| 查询参数 | `score` | `frame.options.score` | int/string | 是 | 反馈分数过滤 |
| 请求头 | `Authorization` | 管理 API 鉴权 | token | 是 | integration token 不在 allowlist |
| Cookie | `ghost-admin-api-session` | session 鉴权 | cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):397 注册：`router.get('/feedback/:id', mw.authAdminApi, http(api.feedbackMembers.browse));`
2. `mw.authAdminApi` 先做后台鉴权、CORS、host redirect 与 token 权限检查，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):95。`feedback` 不在 integration token allowlist 中，因此该接口默认不对 integration token 开放。
3. endpoint 在 [feedback-members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/feedback-members.js):9，要求 `data.id`，并允许 `limit/page/order/score`。
4. `query(frame)` 进入 `feedbackService.controller.browse(frame)`，见 [audience-feedback-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/audience-feedback/audience-feedback-controller.js):84。
5. `browse(frame)` 读取：
   - `postId = frame.data.id`
   - `limit/page`
   - 若存在 `score`，执行 `parseInt(frame.options.score)`
6. 随后调用 `repository.getForPost(postId, options)`，见 [feedback-repository.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/audience-feedback/feedback-repository.js):57。
7. repository 构造 NQL filter：`post_id:'${postId}'`，若传入 `score` 则拼接 `+score:${options.score}`，并读取 `member` 关联后直接返回 `member` 对象、`score`、`created_at`。
8. 敏感输出点在于：接口会返回反馈成员对象，具体字段集合依赖 `member` relation 的序列化行为。

## 4. 漏洞列表

### 漏洞 1: 反馈接口向后台暴露 member 关联对象，存在过度数据暴露待验证
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  `getForPost()` 直接把 `feedback.member` 放入响应。当前代码未在此处显式裁剪 member 字段。如果 `member` 关系序列化包含超出“反馈展示所需”的字段，例如 email、labels、newsletter、suppression 信息，则该接口可能构成过度数据暴露。
- 漏洞触发数据流：
  `GET /ghost/api/admin/feedback/:id` -> `feedbackService.controller.browse()` -> `FeedbackRepository.getForPost()` -> `withRelated: ['member']` -> `member` relation 原样进入响应
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/feedback/<post_id>?limit=10&page=1 HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/admin/feedback/<post_id>?limit=10&page=1' \
  -H 'Cookie: ghost-admin-api-session=REDACTED'
```
- 影响：
  若 member relation 未裁剪，可能让后台调用方拿到多于“反馈列表”所需的 member 信息。
- 利用前提：
  需要后台权限。
- 现有防护：
  integration token 默认被拦截；仅后台用户可访问。
- 绕过/失败原因分析：
  如果 `member` relation 的输出本身已做字段白名单，这个问题不成立。

### 漏洞 2: `score` 过滤值仅做 `parseInt`，异常值进入查询拼接
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  `browse()` 对 `score` 只做 `parseInt`，随后 repository 在 `score !== undefined` 时直接把值拼到 filter。如果传入非数字字符串，可能形成 `NaN` 进入 NQL filter。当前更像健壮性问题，而不是已确认注入。
- 漏洞触发数据流：
  `score=<untrusted>` -> `parseInt(...)` -> `options.score = NaN` -> `filter += +score:NaN`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/feedback/<post_id>?score=abc HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/feedback/<post_id>?score=abc' \
  -H 'Cookie: ghost-admin-api-session=REDACTED'
```
- 影响：
  主要是错误处理、异常查询或日志噪音风险。
- 利用前提：
  需要后台权限。
- 现有防护：
  API framework/NQL 层可能进一步拒绝非法 filter。
- 绕过/失败原因分析：
  目前没有证据表明这能突破查询边界。

## 5. 待验证点
- `feedback.member` 的最终输出字段集合。
- `score=NaN` 或极端大数时底层查询的实际行为。
- 后台前端消费该接口时是否对 member 信息再次做裁剪。

## 6. 结论
该接口当前未见明显高危注入或越权问题。主要关注点是 member 关联对象是否过度暴露，以及 `score` 过滤输入的健壮性。
