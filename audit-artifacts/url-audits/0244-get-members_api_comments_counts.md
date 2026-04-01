# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentsMembers.counts`
- 路由/URL：`GET /members/api/comments/counts`
- 文件位置：`ghost/core/core/server/web/comments/routes.js`
- 认证要求：匿名可访问；带公共缓存头

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Query | `ids` | `frame.options.ids` | 逗号分隔 post ids | 是 | 指定统计目标 |
| Header | 无需认证 | - | - | - | 接口公开可访问 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/comments/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/comments/routes.js):32 注册为 `GET /members/api/comments/counts`。
2. 该路由在 `loadMemberSession` 之前执行，并附带：
   - `cacheControl('public', {maxAge: commentsCountAPI:maxAge})`
3. endpoint 位于 [ghost/core/core/server/api/endpoints/comments-members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments-members.js):126 的 `counts`：
   - `permissions: false`
   - 允许 `ids`
   - 调用 `commentsService.controller.count(frame)`
4. `controller.count()` 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):274：
   - 未传 `ids` 时 `stats.getAllCounts()`
   - 传 `ids` 时按逗号 split 后 `stats.getCountsByPost(ids)`

## 4. 漏洞列表

### 漏洞 1: 公开 comments counts 接口可被用于内容存在性与活跃度枚举
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  接口匿名可用，且支持按一组 post ids 查询评论数量。攻击者可利用它批量探测哪些文章存在评论、评论活跃度高低，甚至结合猜测的 post id 空间进行内容存在性枚举。
- 漏洞触发数据流：
  `GET /members/api/comments/counts?ids=...`
  -> `api.commentsMembers.counts`
  -> `commentsService.controller.count`
  -> `stats.getCountsByPost(ids)`
- 漏洞触发 URL 参数构造：
```http
GET /members/api/comments/counts?ids=POST1,POST2,POST3 HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/members/api/comments/counts?ids=POST1,POST2,POST3'
```
- 影响：
  主要是公开 engagement 数据枚举。
- 利用前提：
  无需认证。
- 现有防护：
  公共缓存与 `maxLimitCap` 不适用于此路由。

## 5. 待验证点
- `ids` 数量是否存在上限，避免大规模枚举和高成本查询。
- `getAllCounts()` 是否会返回全站过多统计信息。

## 6. 结论
该接口设计上就是公开计数能力，主要风险是匿名 engagement 枚举和潜在性能边界，而不是传统越权问题。
