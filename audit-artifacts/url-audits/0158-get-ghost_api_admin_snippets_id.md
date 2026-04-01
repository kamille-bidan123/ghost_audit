# 接口审计报告

## 1. 审计入口
- 审计函数：`api.snippets.read`
- 路由/URL：`GET /ghost/api/admin/snippets/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L367)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | snippet 主键 |
| 查询参数 | `formats` | `req.query.formats` | string/array | 是 | `mobiledoc` / `lexical` |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L367) 注册为 `GET /ghost/api/admin/snippets/:id`。
2. 控制器 [snippets.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/snippets.js#L38) 允许 `formats` 和 `id`。
3. `read.query(frame)` 调用 `models.Snippet.findOne(frame.data, frame.options)`。
4. `Snippet.toJSON()` 会根据 `formats` 保留 `mobiledoc` 或 `lexical`，默认仅返回 `mobiledoc`，见 [snippet.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/snippet.js#L42)。
5. serializer 会把完整 snippet 正文返回到 JSON 响应，见 [snippets mapper](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/mappers/snippets.js#L7)。

## 4. 漏洞列表

### 漏洞 1: 未发现可确认的高可信可利用漏洞
- 结论：未发现
- 漏洞等级：无
- 漏洞原理：
  单对象读取接口不对 integration token 开放，且格式选择仅限已知格式。当前静态代码未见明显漏洞。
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
- 需要确认哪些 staff 角色具备 snippet 读取权限，因为接口会返回完整富文本内容。

## 6. 结论
该接口本身没有暴露出明显漏洞，重点仍在于 snippet 内容的消费端。
