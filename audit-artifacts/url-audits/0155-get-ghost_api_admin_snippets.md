# 接口审计报告

## 1. 审计入口
- 审计函数：`api.snippets.browse`
- 路由/URL：`GET /ghost/api/admin/snippets`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L366)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 查询参数 | `limit` | `req.query.limit` | number/string | 是 | 分页大小 |
| 查询参数 | `order` | `req.query.order` | string | 是 | 排序 |
| 查询参数 | `page` | `req.query.page` | number | 是 | 分页 |
| 查询参数 | `formats` | `req.query.formats` | string/array | 是 | `mobiledoc` / `lexical` |
| 查询参数 | `filter` | `req.query.filter` | string | 是 | 模型过滤 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L366) 注册为 `GET /ghost/api/admin/snippets`。
2. `tokenPermissionCheck` 中没有 `snippets` allowlist，因此 integration token 无法访问该接口，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js#L45)。
3. 控制器 [snippets.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/snippets.js#L14) 允许 `limit/order/page/formats/filter`。
4. `formats` 仅允许 `models.Snippet.allowedFormats = ['mobiledoc', 'lexical']`，见 [snippets.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/snippets.js#L26) 与 [snippet.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/snippet.js#L62)。
5. `browse.query(frame)` 调用 `models.Snippet.findPage(frame.options)`。
6. 输出序列化位于 [snippets.js mapper](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/mappers/snippets.js#L7)，会返回：
   - `id`
   - `name`
   - `mobiledoc`
   - `lexical`
   - `created_at`
   - `updated_at`
7. `Snippet.parse()` 会把存储时的 transform-ready URL 转回绝对 URL，因此列表响应会直接暴露 snippet 全量内容和站点绝对资源链接，见 [snippet.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/snippet.js#L28)。

## 4. 漏洞列表

### 漏洞 1: 未发现可确认的高可信可利用漏洞
- 结论：未发现
- 漏洞等级：无
- 漏洞原理：
  该接口不对 integration token 开放，且 `formats` 受白名单约束。当前静态代码中没有看到直接的注入、越权或外部请求路径。
- 漏洞触发数据流：
  不适用。
- 漏洞触发 URL 参数构造：
  不适用。
- 漏洞利用脚本或命令行：
  不适用。
- 影响：
  当前静态审计下未发现可直接利用的安全缺陷。
- 现有防护：
  `mw.authAdminApi`、integration token 拒绝、`formats` 白名单。

## 5. 待验证点
- 需要确认是否存在过多 staff 角色拥有 snippet 读取权限；因为该接口会返回 snippet 完整内容，而非摘要。
- 需要确认 `limit` 是否存在全局上限；若没有，理论上可被用来拉取全部 snippet 内容，但 snippet 总量通常较小。

## 6. 结论
这个接口更像一个后台内容读取面。当前没有明确漏洞，但它会返回完整 snippet 内容，因此权限最小化仍值得关注。
