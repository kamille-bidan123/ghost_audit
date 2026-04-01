# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentsMembers.browse`
- 路由/URL：`GET /members/api/comments`
- 文件位置：`ghost/core/core/server/web/comments/routes.js`
- 认证要求：读接口允许匿名访问；会在 `loadMemberSession` 后带入可选 member 上下文

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Query | `post_id` / `include` / `page` / `limit` / `filter` / `order` | `frame.options` | string/number | 是 | 评论查询条件 |
| Cookie | 成员 session | `loadMemberSession` | Session Cookie | 是 | 用于 `liked` 等上下文 |
| Header | `Origin` | Header | URL | 是 | members app 全局 CORS |

## 3. 数据流分析

1. comments router 在 [ghost/core/core/server/web/comments/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/comments/routes.js):31：
   - `router.use(membersService.middleware.loadMemberSession)`
   - `router.use(shared.middleware.maxLimitCap)`
   - `router.get('/', http(api.commentsMembers.browse))`
2. endpoint 位于 [ghost/core/core/server/api/endpoints/comments-members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments-members.js):5 的 `browse`：
   - `permissions: false`
   - 允许 `include=member,replies,replies.member,...,liked,post,parent`
   - 调用 `commentsService.controller.browse(frame)`
3. `browse()` 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):88：
   - 若指定 `post_id`，把它与外部 filter 合并
   - 调用 `service.getComments(frame.options)`
4. `getComments()` 位于 [ghost/core/core/server/services/comments/comments-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js):155：
   - `checkEnabled()`
   - `models.Comment.findPage({...options, parentId:null})`
5. 因此该接口允许匿名或已登录成员浏览顶层评论列表，并可通过 include 拉出 member/replies/liked 等派生信息。

## 4. 漏洞列表

### 漏洞 1: 匿名评论浏览支持丰富 include，存在待验证的成员资料与互动信息暴露面
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  该接口 `permissions: false`，并允许公开请求通过 `include=member,replies,replies.member,liked,count.likes,...` 获取较丰富的评论关联数据。若 Comment serializer 未严格裁剪 member 字段，匿名调用方可能获得超出前端展示所需的成员信息与互动关系。
- 漏洞触发数据流：
  `GET /members/api/comments?include=member,replies.member,liked`
  -> `api.commentsMembers.browse`
  -> `commentsService.controller.browse`
  -> `models.Comment.findPage({... parentId:null})`
  -> 返回评论及关联 member/liked 数据
- 漏洞触发 URL 参数构造：
```http
GET /members/api/comments?post_id=POST_ID&include=member,replies.member,liked&page=1&limit=50 HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/members/api/comments?post_id=POST_ID&include=member,replies.member,liked&page=1&limit=50'
```
- 影响：
  可能泄露评论成员身份、互动偏好或其他个人资料字段。
- 利用前提：
  comments 功能开启。
- 现有防护：
  `include` 有 allowlist，`maxLimitCap` 限制单次结果量。

## 5. 待验证点
- Comment/member serializer 的实际字段裁剪范围。
- 匿名与已登录 member 请求在 `liked`/`member` 字段上的差异。
- `filter` 可用字段和复杂查询性能边界。

## 6. 结论
该接口是公开评论读取主入口。核心风险不在访问控制，而在“公开读取到底暴露了多少成员与互动数据”。
