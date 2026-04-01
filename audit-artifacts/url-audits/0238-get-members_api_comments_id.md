# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentsMembers.read`
- 路由/URL：`GET /members/api/comments/:id`
- 文件位置：`ghost/core/core/server/web/comments/routes.js`
- 认证要求：读接口允许匿名访问；可选 member session 影响上下文字段

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.data.id` | comment id | 是 | 目标评论 ID |
| Query | `include` | `frame.options.include` | 关联列表 | 是 | 可含 member/post/parent 等 |
| Cookie | 成员 session | `loadMemberSession` | Session Cookie | 是 | 影响 `liked` 等字段 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/comments/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/comments/routes.js):43 注册为 `GET /members/api/comments/:id`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/comments-members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments-members.js):51：
   - `permissions: false`
   - 调用 `commentsService.controller.read(frame)`
3. `controller.read()` 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):191：
   - 调用 `service.getCommentByID(frame.data.id, frame.options)`
4. `getCommentByID()` 位于 [ghost/core/core/server/services/comments/comments-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js):284：
   - `checkEnabled()`
   - `models.Comment.findOne({id}, options)`
   - 找不到返回 `NotFoundError`

## 4. 漏洞列表

### 漏洞 1: 单评论公开读取接口允许 include member/post/parent，存在待验证的隐私扩散面
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  该接口公开可用，且 allowlist 包含 `member`、`post`、`parent` 等关联。若 Comment serializer 未严格限制 member 字段，匿名读取单条评论时可能获取超出评论展示需求的成员资料。
- 漏洞触发数据流：
  `GET /members/api/comments/:id?include=member,post,parent`
  -> `api.commentsMembers.read`
  -> `commentsService.controller.read`
  -> `models.Comment.findOne({id}, options)`
- 漏洞触发 URL 参数构造：
```http
GET /members/api/comments/COMMENT_ID?include=member,post,parent HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/members/api/comments/COMMENT_ID?include=member,post,parent'
```
- 影响：
  主要是单条评论及其作者/上下文信息的公开暴露边界。
- 利用前提：
  comments 功能开启。
- 现有防护：
  `include` 有 allowlist。

## 5. 待验证点
- 被删除/隐藏评论在 members read 下的返回行为。
- serializer 对 member/post/parent 的字段裁剪。
- 非法 comment id 是否有可区分的错误侧信道。

## 6. 结论
该接口风险不高，重点在于匿名单对象读取的字段最小化和隐藏评论的可见性边界。
