# 接口审计报告

## 1. 审计入口
- 审计函数：`api.snippets.add`
- 路由/URL：`POST /ghost/api/admin/snippets`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L368)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| Body | `snippets[0].name` | JSON Body | string | 是 | snippet 名称 |
| Body | `snippets[0].mobiledoc` | JSON Body | string(JSON) | 是 | 可选内容格式 |
| Body | `snippets[0].lexical` | JSON Body | string(JSON) | 是 | 可选内容格式 |
| 查询参数 | `formats` | `req.query.formats` | string/array | 是 | 影响返回格式 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L368) 注册为 `POST /ghost/api/admin/snippets`。
2. integration token 不在 `snippets` allowlist 中，无法调用该接口。
3. 输入结构通过 schema validator 进入 `@tryghost/admin-api-schema`，见 [validators/input/snippets.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/validators/input/snippets.js#L1)。
4. 控制器 [snippets.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/snippets.js#L61) 直接执行 `models.Snippet.add(frame.data.snippets[0], frame.options)`。
5. `Snippet.formatOnWrite()` 位于 [snippet.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/snippet.js#L13)：
   - 若存在 `mobiledoc`，执行 `mobiledocToTransformReady(...)`
   - 若存在 `lexical`，执行 `lexicalToTransformReady(...)`
6. 创建成功后，serializer 会按 `formats` 返回对应内容格式。

## 4. 漏洞列表

### 漏洞 1: snippet 内容是持久化内容注入源
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  该接口允许后台用户持久化 `mobiledoc` 或 `lexical` 富文本。接口层本身没有做 HTML 清洗，而是把数据规范化后写入数据库。因此如果后续任一消费端对 snippet 内容存在危险渲染，`POST /snippets` 就是原始持久化注入入口。
- 漏洞触发数据流：
  `POST /ghost/api/admin/snippets`
  -> `api.snippets.add`
  -> `models.Snippet.add`
  -> `Snippet.formatOnWrite`
  -> `mobiledoc/lexical` 持久化
  -> 下游管理端或前台消费 snippet
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/snippets HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
Content-Type: application/json

{
  "snippets": [
    {
      "name": "promo",
      "lexical": "{\"root\":{\"children\":[{\"type\":\"paragraph\",\"children\":[{\"type\":\"text\",\"text\":\"payload\"}],\"version\":1}],\"type\":\"root\",\"version\":1}}"
    }
  ]
}
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/snippets' \
  -X POST \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  -H 'Content-Type: application/json' \
  --data @snippet-payload.json
```
- 影响：
  若消费端存在危险渲染，可演变为存储型 XSS 或内容污染。
- 利用前提：
  需要存在未转义的 snippet 消费点。
- 现有防护：
  接口不对 integration token 开放；格式字段受模型逻辑约束。
- 修复建议：
  审计所有 snippet 消费端并统一 escape；必要时限制可用节点和卡片。

## 5. 待验证点
- 需要确认 snippet 在 admin 和 theme/portal 侧的所有消费点是否安全渲染。
- 需要确认 body 大小和 snippet 数量是否存在更严格业务上限。

## 6. 结论
这个接口本身没有直接的授权绕过，但它是一个典型的持久化内容写入口，真正风险取决于 snippet 的下游渲染链。
