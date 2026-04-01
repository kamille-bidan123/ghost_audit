# 接口审计报告

## 1. 审计入口
- 审计函数：`api.tags.destroy`
- 路由/URL：`DELETE /ghost/api/admin/tags/:id`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.options.id` | tag id | 是 | 目标标签 ID |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):111 注册为 `DELETE /ghost/api/admin/tags/:id`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/tags.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tags.js):115 的 `destroy`：
   - `permissions: true`
   - 调用 `models.Tag.destroy({...frame.options, require:true})`
3. `Tag.destroy()` 位于 [ghost/core/core/server/models/tag.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/tag.js):189：
   - `fetch({id, withRelated:['posts']})`
   - 若不存在则 `NotFoundError`
   - 对 `tag.related('posts').detach(null, options)`，先解除与所有 posts 的关系
   - 再 `tag.destroy(options)`
4. 该接口不删除文章，但会从所有关联文章上批量移除此 tag。

## 4. 漏洞列表

### 漏洞 1: 删除单个 tag 会批量影响所有关联文章的分类结果，是隐式批量内容变更入口
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  虽然接口表面上是“删除一个标签”，但模型实现会先 `detach` 所有相关文章，再删除 tag 本身。因此一次调用可批量影响大量文章的标签、路由分类、主题展示和 feed 结构。对后台被控场景，这是一条隐蔽的批量内容破坏路径。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/tags/:id`
  -> `api.tags.destroy`
  -> `models.Tag.destroy`
  -> `fetch(withRelated:['posts'])`
  -> `tag.related('posts').detach()`
  -> `tag.destroy()`
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/tags/TAG_ID HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/tags/TAG_ID' \
  -X DELETE \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  可一次性改变大量文章的标签归属、列表页和过滤结果。
- 利用前提：
  需要后台权限。
- 现有防护：
  仅后台鉴权。

## 5. 待验证点
- 删除高关联 tag 时的事务性和失败回滚边界。
- detach 后是否触发 post 相关缓存/搜索索引/统计重建。
- integration token 是否可执行 tag destroy。

## 6. 结论
该接口虽是单对象删除，但实际业务影响是批量的。标签删除应被视为内容结构级变更，而不是低风险元数据操作。
