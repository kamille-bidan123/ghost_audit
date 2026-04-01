# 接口审计报告

## 1. 审计入口
- 审计函数：`api.posts.edit`
- 路由/URL：`PUT /ghost/api/admin/posts/:id`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.options.id` | post id | 是 | 目标文章 ID |
| JSON Body | `posts[0].*` | `frame.data.posts[0]` | post 对象 | 是 | 标题、内容、状态、可见性、作者等 |
| Query | `newsletter` / `email_segment` | `frame.options` | slug/filter | 是 | 影响邮件发送链路 |
| Query | `source` / `formats` / `save_revision` / `force_rerender` | `frame.options` | string/bool | 是 | 渲染与保存行为 |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):37 注册为 `PUT /ghost/api/admin/posts/:id`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/posts.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/posts.js):157 的 `edit`：
   - 允许更新高权限属性 `status/authors/visibility`
   - 调用 `postsService.editPost(frame, {eventHandler})`
3. `editPost()` 位于 [ghost/core/core/server/services/posts/posts-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/posts/posts-service.js):55：
   - `postEmailHandler.validateBeforeSave(frame)`
   - `models.Post.edit(frame.data.posts[0], frame.options)`
   - `postEmailHandler.createOrRetryEmail(model)`
   - 根据状态变化触发 cache invalidation 事件
4. `validateBeforeSave()` 位于 [ghost/core/core/server/services/posts/post-email-handler.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/posts/post-email-handler.js):18：
   - 若目标状态是 `published` 或 `sent`，读取现有 post 状态
   - 结合 `newsletter` 与 `email_segment` 判断是否要发邮件
   - 对 `email_segment` 调用 `models.Member.findPage({filter: ...})` 做过滤器合法性校验
   - `emailService.checkCanSendEmail(newsletter, emailRecipientFilter)`
5. `createOrRetryEmail()` 位于同文件：86
   - 若 post 切换到邮件发送状态并有 newsletter
   - 创建或重试 email 发送对象
6. 因此该接口不仅是“文章编辑”，还可能触发 newsletter 发送准备链路。

## 4. 漏洞列表

### 漏洞 1: 单篇文章编辑可直接触发邮件发送准备链路，凭证泄露后可转化为内容外发能力
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  当调用方把文章状态改为 `published` 或 `sent`，并提供 `newsletter/email_segment` 条件时，`editPost()` 会通过 `postEmailHandler` 校验并创建或重试对应 email 发送对象。也就是说，这个接口不仅修改内容，还能把内容推进到邮件发送链路。一旦后台凭证泄露，攻击者可借此把恶意内容或未公开内容投递到订阅者群体。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/posts/:id`
  -> `api.posts.edit`
  -> `postsService.editPost`
  -> `postEmailHandler.validateBeforeSave`
  -> `models.Post.edit`
  -> `postEmailHandler.createOrRetryEmail`
  -> `emailService.createEmail()/retryEmail()`
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/posts/POST_ID?newsletter=weekly&email_segment=all HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
Content-Type: application/json

{
  "posts": [
    {
      "id": "POST_ID",
      "status": "published",
      "title": "Malicious Update",
      "html": "<p>Injected content</p>"
    }
  ]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/posts/POST_ID?newsletter=weekly&email_segment=all' \
  -X PUT \
  -H 'Authorization: Ghost REDACTED' \
  -H 'Content-Type: application/json' \
  --data '{"posts":[{"id":"POST_ID","status":"published","html":"<p>Injected content</p>","title":"Malicious Update"}]}'
```
- 影响：
  可把后台内容编辑能力升级成订阅者邮件投递能力。
- 利用前提：
  需要后台权限和可用 newsletter 配置。
- 现有防护：
  `checkCanSendEmail` 与 `email_segment` 过滤器合法性校验。

### 漏洞 2: `email_segment` 允许调用方输入成员过滤器，存在待验证的高成本查询与目标群体探测面
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  `validateBeforeSave()` 使用 `models.Member.findPage({filter: emailRecipientFilter, limit:1})` 验证 `email_segment`。这意味着后台调用方可向成员查询引擎注入任意合法 filter。虽然目的是校验合法性，但复杂 NQL 过滤器可能成为高成本查询入口，也可能被用来试探某些标签/分群是否存在。
- 漏洞触发数据流：
  `email_segment`
  -> `postEmailHandler.validateEmailRecipientFilter`
  -> `models.Member.findPage({filter, limit:1})`
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/posts/POST_ID?newsletter=weekly&email_segment=label:vip+status:free HTTP/1.1
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/posts/POST_ID?newsletter=weekly&email_segment=label:vip%2Bstatus:free' \
  -X PUT \
  -H 'Authorization: Ghost REDACTED' \
  -H 'Content-Type: application/json' \
  --data '{"posts":[{"id":"POST_ID","status":"published"}]}'
```
- 影响：
  更偏向后台滥用与分群探测，不是直接越权。
- 利用前提：
  需要后台权限。
- 现有防护：
  无效 filter 会被拦截为 `BadRequestError`。

## 5. 待验证点
- 文章编辑触发 email 创建后，真正发送前还会经过哪些额外审核或异步队列保护。
- integration token 是否允许更新 `status`、`visibility`、`authors` 这类 `unsafeAttrs`。
- `models.Post.edit()` 对 HTML/lexical/custom_template 的清洗边界。

## 6. 结论
这是 posts 批次里风险最高的接口之一，因为它把内容编辑和邮件发送准备链路耦合在一起。凭证泄露后，攻击者不仅能改内容，还能推进外发。
