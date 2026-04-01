# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentsMembers.destroy`
- 路由/URL：`DELETE /members/api/comments/:id`
- 文件位置：`ghost/core/core/server/web/comments/routes.js`
- 认证要求：需要 member session，且 `checkMemberCommenting` 允许评论能力

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.options.id` | comment id | 是 | 目标评论 ID |
| Cookie | 成员 session | `loadMemberSession` | Session Cookie | 是 | 决定 member 身份 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/comments/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/comments/routes.js):49 注册为 `DELETE /members/api/comments/:id`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/comments-members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments-members.js):111 的 `destroy`：
   - `permissions: false`
   - 直接调用 `commentsService.controller.destroy()`
3. `controller.destroy()` 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):269：
   - 无视 path `id`
   - 直接抛出 `MethodNotAllowedError('You cannot destroy comments.')`
4. 实际成员删除评论逻辑并不在本 DELETE 路由里，而是通过 `PUT /members/api/comments/:id` 且 body 中 `status='deleted'` 走 `controller.edit()` 完成。

## 4. 漏洞列表

### 漏洞 1: DELETE 路由与实际业务删除语义不一致，容易导致客户端误用和安全控制错位
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  路由层暴露了 `DELETE /members/api/comments/:id`，但 endpoint 实现永远返回 `MethodNotAllowed`。真实删除路径却隐藏在 `PUT status=deleted`。这种语义错位容易导致客户端、审计工具和安全策略把“删除评论”权限理解错，从而漏掉真正的删除链路。
- 漏洞触发数据流：
  `DELETE /members/api/comments/:id`
  -> `api.commentsMembers.destroy`
  -> `commentsService.controller.destroy()`
  -> `MethodNotAllowedError`
- 漏洞触发 URL 参数构造：
```http
DELETE /members/api/comments/COMMENT_ID HTTP/1.1
Host: target
Cookie: MEMBERS_SESSION=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/members/api/comments/COMMENT_ID' \
  -X DELETE \
  -H 'Cookie: MEMBERS_SESSION=REDACTED'
```
- 影响：
  主要是接口语义混乱与安全审计遗漏风险，不是直接越权。
- 利用前提：
  无特别前提。
- 现有防护：
  当前实现直接拒绝 DELETE。

## 5. 待验证点
- 前端客户端是否仍在调用 DELETE，还是已经统一迁移到 PUT `status=deleted`。
- 是否有 WAF/审计策略只盯 DELETE 而忽略 PUT 删除语义。

## 6. 结论
该接口本身不具备删除能力，但它会误导审计与客户端实现。真正需要关注的删除路径是 `PUT /members/api/comments/:id`。
