# 接口审计报告

## 1. 审计入口
- 审计函数：`api.posts.bulkEdit`
- 路由/URL：`PUT /ghost/api/admin/posts/bulk`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Query | `filter` | `frame.options.filter` | NQL filter | 是 | 批量选择目标文章 |
| JSON Body | `bulk.action` | `frame.data.bulk.action` | string | 是 | `unpublish/unschedule/feature/unfeature/access/addTag` |
| JSON Body | `bulk.meta.*` | `frame.data.bulk.meta` | object | 是 | 可见性、tiers、tags 等 |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):34 注册为 `PUT /ghost/api/admin/posts/bulk`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/posts.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/posts.js):203 的 `bulkEdit`：
   - 要求 `data.action`
   - 要求 `options.filter`
   - `permissions: {method:'edit'}`
   - 调用 `postsService.bulkEdit(frame.data.bulk, frame.options)`
3. `bulkEdit()` 位于 [ghost/core/core/server/services/posts/posts-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/posts/posts-service.js):105：
   - 根据 `action` 分发到 `#updatePosts()` 或 `#bulkAddTags()`
   - 支持批量 `unpublish/unschedule/feature/unfeature/access/addTag`
   - `#updatePosts()` 会用 `models.Post.getFilteredCollectionQuery({filter,status:'all'})` 拉取命中 post ids
   - 再批量更新 `posts/posts_meta/posts_products`
4. 批量编辑默认覆盖 `status:'all'`，因此 filter 可命中 draft、scheduled、published、sent 等多类文章。

## 4. 漏洞列表

### 漏洞 1: 批量编辑接口以 NQL filter 选择目标，凭证泄露后可一次性大范围篡改文章状态与访问控制
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口把“目标选择”完全交给调用方提供的 `filter`。随后 `#updatePosts()` 会在 `status:'all'` 范围内取出所有命中文章并执行批量更新。攻击者一旦拿到后台凭证，就能用一条请求批量取消发布、取消定时、批量改为付费可见或批量添加标签，破坏范围远大于单对象编辑。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/posts/bulk?filter=...`
  -> `api.posts.bulkEdit`
  -> `postsService.bulkEdit`
  -> `#updatePosts/#bulkAddTags`
  -> `models.Post.getFilteredCollectionQuery({status:'all'})`
  -> 批量更新目标文章
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/posts/bulk?filter=status:published HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
Content-Type: application/json

{
  "bulk": {
    "action": "unpublish",
    "meta": {}
  }
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/posts/bulk?filter=status:published' \
  -X PUT \
  -H 'Authorization: Ghost REDACTED' \
  -H 'Content-Type: application/json' \
  --data '{"bulk":{"action":"unpublish","meta":{}}}'
```
- 影响：
  可一次性影响大量文章，是高效的内容破坏与访问控制篡改入口。
- 利用前提：
  需要后台权限。
- 现有防护：
  action 有 allowlist。

### 漏洞 2: `addTag` 支持按名称自动建新 tag，具备批量污染内容分类面的能力
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `#bulkAddTags()` 在遇到无 `id` 的 tag 时会直接 `models.Tag.add(tag, ...)` 新建标签，然后写入所有命中文章。攻击者可借此批量污染内容分类体系，制造恶意标签、SEO 噪音或审核混淆。
- 漏洞触发数据流：
  `bulk.action=addTag`
  -> `postsService.bulkEdit`
  -> `#bulkAddTags`
  -> `models.Tag.add(tag)`
  -> 批量写入 `posts_tags`
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/posts/bulk?filter=status:published HTTP/1.1
Content-Type: application/json

{
  "bulk": {
    "action": "addTag",
    "meta": {
      "tags": [{"name": "malicious-campaign"}]
    }
  }
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/posts/bulk?filter=status:published' \
  -X PUT \
  -H 'Authorization: Ghost REDACTED' \
  -H 'Content-Type: application/json' \
  --data '{"bulk":{"action":"addTag","meta":{"tags":[{"name":"malicious-campaign"}]}}}'
```
- 影响：
  更偏内容污染和批量运营破坏。
- 利用前提：
  需要后台权限。
- 现有防护：
  tag 数据结构有基础校验。

## 5. 待验证点
- `filter` 支持的字段范围与复杂查询成本。
- integration token 是否可调用批量 edit。
- `access` 动作写 tiers 时，对无效 tier id 的处理和错误回滚边界。

## 6. 结论
该接口是 posts 批次中最具“规模化影响”的写接口。核心风险来自 NQL filter + status:all 的组合，使后台凭证泄露后的批量破坏能力非常强。
