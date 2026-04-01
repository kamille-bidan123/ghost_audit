# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentsMembers.replies`
- 路由/URL：`GET /members/api/comments/:id/replies`
- 文件位置：`ghost/core/core/server/web/comments/routes.js`
- 认证要求：读接口允许匿名访问；可选 member session 影响上下文字段

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.options.id` | parent comment id | 是 | 目标父评论 |
| Query | `include` / `page` / `limit` / `filter` / `order` | `frame.options` | string/number | 是 | replies 查询控制 |
| Cookie | 成员 session | `loadMemberSession` | Session Cookie | 是 | 影响 `liked` 等字段 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/comments/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/comments/routes.js):44 注册为 `GET /members/api/comments/:id/replies`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/comments-members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments-members.js):30 的 `replies`。
3. `controller.replies()` 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):177：
   - 调用 `service.getReplies(frame.options.id, _.omit(frame.options, 'id'))`
4. `getReplies()` 位于 [ghost/core/core/server/services/comments/comments-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js):206：
   - `checkEnabled()`
   - `models.Comment.findPage({...options, parentId:id})`

## 4. 漏洞列表

### 漏洞 1: replies 公开读取可暴露评论线程结构与成员互动关系
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  该接口允许匿名枚举某个父评论下的所有 replies，并通过 include 获取 `member`、`liked`、`count.likes` 等线程上下文。这会公开评论社交图谱的一部分，风险取决于 serializer 是否最小化。
- 漏洞触发数据流：
  `GET /members/api/comments/:id/replies?include=member,liked,count.likes`
  -> `api.commentsMembers.replies`
  -> `commentsService.controller.replies`
  -> `models.Comment.findPage({... parentId:id})`
- 漏洞触发 URL 参数构造：
```http
GET /members/api/comments/COMMENT_ID/replies?include=member,liked,count.likes&page=1&limit=100 HTTP/1.1
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/members/api/comments/COMMENT_ID/replies?include=member,liked,count.likes&page=1&limit=100'
```
- 影响：
  主要是公开线程结构与参与者信息暴露。
- 利用前提：
  comments 功能开启。

## 5. 待验证点
- `order` 是否可被外部控制；若未传默认行为是什么。
- 隐藏/删除 replies 的可见性规则。
- serializer 对 member 信息的裁剪。

## 6. 结论
该接口是公开评论线程读取面，风险与主评论列表类似，重点在公开返回字段的最小化。
