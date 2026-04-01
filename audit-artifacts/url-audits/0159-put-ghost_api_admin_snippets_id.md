# 接口审计报告

## 1. 审计入口
- 审计函数：`api.snippets.edit`
- 路由/URL：`PUT /ghost/api/admin/snippets/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L369)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | snippet 主键 |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| Body | `snippets[0].name` | JSON Body | string | 是 | snippet 名称 |
| Body | `snippets[0].mobiledoc` | JSON Body | string(JSON) | 是 | 可选内容格式 |
| Body | `snippets[0].lexical` | JSON Body | string(JSON) | 是 | 可选内容格式 |
| 查询参数 | `formats` | `req.query.formats` | string/array | 是 | 影响返回格式 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L369) 注册为 `PUT /ghost/api/admin/snippets/:id`。
2. integration token 不被允许访问 `snippets`。
3. 控制器 [snippets.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/snippets.js#L82) 要求 `options.id`，随后执行 `models.Snippet.edit(frame.data.snippets[0], frame.options)`。
4. `Snippet.formatOnWrite()` 会对 `mobiledoc/lexical` 做 transform-ready 规范化后再写入数据库，见 [snippet.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/snippet.js#L13)。

## 4. 漏洞列表

### 漏洞 1: snippet 更新接口属于持久化内容注入入口
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  与新增接口相同，更新接口允许直接持久化 `mobiledoc/lexical` 内容，本身不做 HTML 清洗。如果后续存在危险消费点，这里就是存储型注入的更新入口。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/snippets/:id`
  -> `api.snippets.edit`
  -> `models.Snippet.edit`
  -> `Snippet.formatOnWrite`
  -> 内容持久化
  -> 下游页面/组件消费
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/snippets/6645f31c9c8d3a0012345678 HTTP/1.1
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
curl 'https://target/ghost/api/admin/snippets/6645f31c9c8d3a0012345678' \
  -X PUT \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  -H 'Content-Type: application/json' \
  --data @snippet-update.json
```
- 影响：
  取决于下游消费点，最坏可能演变为存储型 XSS 或内容污染。
- 利用前提：
  需要存在未转义消费端。
- 现有防护：
  integration token 拒绝；格式规范化。
- 修复建议：
  统一审计 snippet 消费端，并视业务限制富文本能力。

## 5. 待验证点
- 需要确认是否有任何 theme 或 admin 组件把 snippet 作为 HTML 直出。

## 6. 结论
该接口没有直接的授权问题，但依然是富文本持久化入口。
