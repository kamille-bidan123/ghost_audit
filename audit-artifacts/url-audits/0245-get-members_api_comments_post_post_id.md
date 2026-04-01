# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentsMembers.browse`
- 路由/URL：`GET /members/api/comments/post/:post_id`
- 文件位置：`ghost/core/core/server/web/comments/routes.js`
- 认证要求：读接口允许匿名访问；可选 member session 影响上下文字段

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `post_id` | `frame.options.post_id` | post id | 是 | 目标文章 ID |
| Query | `include` / `page` / `limit` / `filter` / `order` | `frame.options` | string/number | 是 | 查询控制 |
| Cookie | 成员 session | `loadMemberSession` | Session Cookie | 是 | 影响 `liked` 等字段 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/comments/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/comments/routes.js):42 注册为 `GET /members/api/comments/post/:post_id`。
2. endpoint 与 `GET /members/api/comments` 共用 [ghost/core/core/server/api/endpoints/comments-members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments-members.js):5 的 `browse`。
3. `controller.browse()` 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):88：
   - 如果已有 `filter`，则通过 `mongoTransformer` 把 `post_id` 与外部查询做 `$and`
   - 否则直接设置 `filter = post_id:...`
   - 调用 `service.getComments(frame.options)`
4. `getComments()` 调用 `models.Comment.findPage({...options,parentId:null})` 返回该文章的顶层评论。

## 4. 漏洞列表

### 漏洞 1: 文章评论列表是公开 engagement 面，支持 filter/include 组合枚举评论参与关系
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  该接口公开可访问，并支持 `include`、`filter`、`order`、分页等能力。对外部调用方而言，它不仅能看评论内容，还能按文章维度枚举评论参与者、回复结构与点赞状态（若 serializer 返回这些字段）。
- 漏洞触发数据流：
  `GET /members/api/comments/post/:post_id?...`
  -> `api.commentsMembers.browse`
  -> `commentsService.controller.browse`
  -> 合并 `post_id + filter`
  -> `models.Comment.findPage({... parentId:null})`
- 漏洞触发 URL 参数构造：
```http
GET /members/api/comments/post/POST_ID?include=member,replies,count.likes&limit=100 HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/members/api/comments/post/POST_ID?include=member,replies,count.likes&limit=100'
```
- 影响：
  主要是文章级评论参与信息的公开枚举。
- 利用前提：
  comments 功能开启。
- 现有防护：
  `maxLimitCap` 会限制 limit。

## 5. 待验证点
- `filter` 可用字段与成本。
- 文章访问控制是否会在 `Comment.findPage` 内对付费/受限文章评论做收缩。
- 匿名用户是否能看到仅限成员可见文章下的评论。

## 6. 结论
该接口是公开文章评论列表主入口，重点风险在访问控制与返回字段边界，需要结合 Comment 模型和内容门控逻辑继续验证。
