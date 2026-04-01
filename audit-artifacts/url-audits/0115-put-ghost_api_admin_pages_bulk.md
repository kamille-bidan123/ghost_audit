# 接口审计报告

## 1. 审计入口
- 审计函数：`api.pages.bulkEdit`
- 路由/URL：`PUT /ghost/api/admin/pages/bulk`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js` -> `ghost/core/core/server/api/endpoints/pages.js` -> `ghost/core/core/server/services/posts/posts-service.js`
- 认证要求：`mw.authAdminApi`；权限声明为 `permissions: {docName: 'posts', method: 'edit'}`。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 查询参数 | `filter` | Querystring | NQL 过滤表达式 | 是 | 必填 |
| Body | `bulk.action` | JSON Body | 字符串 | 是 | 必填；支持 `unpublish/unschedule/feature/unfeature/access/addTag` |
| Body | `bulk.meta.visibility` | JSON Body | 枚举字符串 | 是 | `access` 动作需要 |
| Body | `bulk.meta.tiers` | JSON Body | 数组 | 是 | `access` 动作为 `tiers` 时需要 |
| Body | `bulk.meta.tags` | JSON Body | 数组 | 是 | `addTag` 动作需要，可自动创建不存在 tag |
| 认证凭据 | Session / Admin Token / Integration Token | Header/Cookie | Cookie / `Authorization` | 是 | integration token 允许 `pages -> PUT` |

## 3. 数据流分析
1. 路由定义：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
   `router.put('/pages/bulk', mw.authAdminApi, http(api.pages.bulkEdit));`
2. `mw.authAdminApi` 完成后台用户/API key 认证与 allowlist 检查；integration token 对 `pages -> PUT` 被放行。
3. endpoint 位于 `ghost/core/core/server/api/endpoints/pages.js` 的 `bulkEdit`：
   - `options: ['filter']`
   - `data: ['action','meta']`
   - 校验 `bulk.action` 与 `filter` 必填
   - `query(frame)` 调用 `postsService.bulkEdit(frame.data.bulk, frame.options)`
4. 输入序列化位于 `ghost/core/core/server/api/endpoints/utils/serializers/input/pages.js` 的 `bulkEdit`：
   - 仅调用 `forcePageFilter(frame)`，把用户提供的 NQL 包裹后拼接 `+type:page`
5. 服务层位于 `ghost/core/core/server/services/posts/posts-service.js` 的 `bulkEdit`：
   - `unpublish/unschedule/feature/unfeature/access/addTag` 分支各自处理
   - 通过 `#updatePosts` 或 `#bulkAddTags` 操作实际数据
6. `#updatePosts`：
   - `models.Post.getFilteredCollectionQuery({filter: options.filter, status:'all'})` 取出命中对象 ID
   - 对 `posts` 表执行 `bulkEdit`
   - 部分动作还会修改 `posts_products`
7. `#bulkAddTags`：
   - 若 tag 仅提供 `name`，会先调用 `models.Tag.add(tag, ...)` 自动创建
   - 再把所有命中 page 的 `post_id` 与 tag 建立 `posts_tags` 关系
8. 敏感操作点：
   - 基于可控 `filter` 的批量对象选择
   - 对 `posts/posts_products/posts_tags` 的批量修改
   - `addTag` 分支中的自动建 tag

## 4. 漏洞列表

### 漏洞 1: 高危批量修改面，过滤器一旦过宽即可批量改写所有页面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口设计上支持对匹配 `filter` 的全部页面执行批量状态/可见性/标签修改。`serializers/input/pages.bulkEdit` 只强制 `type:page`，不会收缩业务范围。只要调用方传入过宽过滤器，如 `id:-null`、`status:[draft,published,scheduled]` 或其他匹配全集的 NQL，即可在一次请求中批量改写全部 page。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/pages/bulk?filter=<wide NQL>` -> `api.pages.bulkEdit` -> `serializers/input/pages.bulkEdit(forcePageFilter)` -> `postsService.bulkEdit` -> `#updatePosts/#bulkAddTags` -> `models.Post.getFilteredCollectionQuery(...status:'all')` -> 批量写库。
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/pages/bulk?filter=status:[draft,published,scheduled] HTTP/1.1
Host: example.com
Authorization: Ghost <token>
Content-Type: application/json

{
  "bulk": {
    "action": "unpublish"
  }
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X PUT \
  -H "Authorization: Ghost $TOKEN" \
  -H "Content-Type: application/json" \
  "https://example.com/ghost/api/admin/pages/bulk?filter=status:[draft,published,scheduled]" \
  --data '{"bulk":{"action":"unpublish"}}'
```
- 影响：
  所有页面可能被一键取消发布、改访问级别或被批量打标，属于高破坏性后台操作面。
- 利用前提：
  需要后台身份或泄露的 integration token。
- 现有防护：
  `filter` 与 `action` 必填；页面类型会被强制为 `type:page`。
- 绕过/失败原因分析：
  这不是传统权限绕过，而是批量管理能力本身破坏面很大；安全上应增加更强的确认或更细粒度的 token 范围控制。

### 漏洞 2: NQL 过滤表达式注入到批量查询面，存在复杂查询/资源消耗风险
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  用户提供的 `filter` 会被直接拼接进 `frame.options.filter`，再传入 `models.Post.getFilteredCollectionQuery`。当前代码依赖 `@tryghost/nql` 和 ORM 查询构造器完成解析，没有发现直接拼接原始 SQL 的证据，因此不像 SQL 注入；但复杂 NQL 仍可能触发昂贵查询、宽范围扫描或意外匹配。
- 漏洞触发数据流：
  `filter` -> `serializers/input/pages.bulkEdit(forcePageFilter)` -> `postsService.bulkEdit` -> `getFilteredCollectionQuery`.
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/pages/bulk?filter=(title:'a'*1000)+status:[draft,published,scheduled] HTTP/1.1
Host: example.com
Authorization: Ghost <token>
Content-Type: application/json

{"bulk":{"action":"feature"}}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X PUT \
  -H "Authorization: Ghost $TOKEN" \
  -H "Content-Type: application/json" \
  "https://example.com/ghost/api/admin/pages/bulk?filter=(title:'stress')+status:[draft,published,scheduled]" \
  --data '{"bulk":{"action":"feature"}}'
```
- 影响：
  可能导致大范围误匹配、数据库压力升高或后台管理面阻塞。
- 利用前提：
  需要有效后台身份。
- 现有防护：
  `access` 与 `addTag` 分支对 `visibility/tiers/tags` 做了结构校验。
- 绕过/失败原因分析：
  当前证据不足以证明注入成 SQL/NoSQL；更像复杂查询滥用，需结合实际数据库与 NQL 解析测试。

## 5. 待验证点
- `addTag` 在批量路径上会自动创建不存在的 tag，应继续确认是否能被用于标签膨胀或名称冲突攻击。
- 应验证 `filter` 的长度、复杂度和返回对象数量是否存在统一上限。
- 需要继续测试 integration token 是否能在默认角色下调用全部 bulk action。

## 6. 结论
该接口没有显示出直接的 SQL 注入，但它是典型的高危批量写接口。最主要风险是广范围 NQL 过滤器可导致大批量页面状态和访问级别被一次性改写，且这一路径对 integration token 开放。
