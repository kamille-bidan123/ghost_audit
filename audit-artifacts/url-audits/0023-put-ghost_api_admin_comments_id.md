# 接口审计报告

## 1. 审计入口
- 审计函数：`api.comments.edit`
- 路由/URL：`PUT /ghost/api/admin/comments/:id`
- 文件位置：
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/comment.js`
- 认证要求：`mw.authAdminApi` + `permissions: true`

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `frame.options.id` | 字符串 | 是 | 目标评论 ID |
| Body | `comments[0].id` | `frame.data.comments[0].id` | 字符串 | 是 | endpoint 实际使用 body.id |
| Body | `comments[0].status` | `frame.data.comments[0].status` | 枚举字符串 | 是 | 目标状态 |
| Header | `Authorization` / Cookie | `mw.authAdminApi` | 字符串 | 是 | 后台认证 |

## 3. 数据流分析
1. 路由定义：`router.put('/comments/:id', mw.authAdminApi, http(api.comments.edit));`
2. 先经过 `mw.authAdminApi` 完成后台认证与授权。
3. endpoint `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments.js` 中，`edit` 声明：
   - `options: ['id']`
   - 仅校验 `options.id` 必填
   - `permissions: true`
4. 但 `query(frame)` 实际调用：
```js
models.Comment.edit({
    id: frame.data.comments[0].id,
    status: frame.data.comments[0].status
}, frame.options);
```
5. 也就是说，服务端真正写入的目标 ID 来自 `body.comments[0].id`，而不是路由参数 `frame.options.id`。`frame.options.id` 仅用于通过验证，不参与真正的更新对象选择。
6. `models.Comment.edit()` 经过通用模型层 `filterData()` 只保留允许字段，并最终以 `id: options.id` 作为目标加载模型、以传入 data 更新字段。这里需要注意：在当前代码中 `data` 里包含的 `id` 会被过滤为允许字段，但目标模型是否以 `frame.options.id` 还是 `data.id` 决定，需结合通用 `edit` 流程理解。
7. 从 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/base/plugins/crud.js` 可见，静态 `edit(data, unfilteredOptions)` 使用的是 `const id = options.id; const model = this.forge({id: id});`，因此目标记录仍按路由参数 `options.id` 加载。
8. 换言之，body 里的 `comments[0].id` 会作为更新字段进入 `save(data, options)`，而不是查找键。这使数据流出现“路径 id 与 body id 不一致”的语义混乱。
9. `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/data/schema/schema.js` 对 `comments.status` 约束为 `published|hidden|deleted`，因此状态字段本身受枚举限制。
10. 该接口的敏感操作点是：后台可更改评论状态；路径参数与 body 参数存在双 ID 来源。

## 4. 漏洞列表

### 漏洞 1: 路径 ID 与 Body ID 不一致导致的语义混乱
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：接口用 `options.id` 通过验证并定位目标记录，但 `query()` 又从 body 取 `comments[0].id` 放入更新对象。虽然从通用 `crud.edit()` 看目标记录仍按路径参数加载，但 body 中额外出现一个可控 `id` 字段会引入歧义，增加未来改造或下游 hooks 误用的风险。
- 漏洞触发数据流：`path.id -> frame.options.id -> models.Comment.edit(..., frame.options)` 与 `body.comments[0].id -> query data.id -> save(data, options)` 双轨并存。
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/comments/COMMENT_A HTTP/1.1
Content-Type: application/json

{
  "comments": [{
    "id": "COMMENT_B",
    "status": "hidden"
  }]
}
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/comments/COMMENT_A' \
  -X PUT \
  -H 'Content-Type: application/json' \
  -H 'Cookie: ghost-admin-api-session=REDACTED' \
  --data '{"comments":[{"id":"COMMENT_B","status":"hidden"}]}'
```
- 影响：当前证据更像是实现缺陷和可维护性风险；若某些 hooks、审计或后续逻辑信任 body.id，可能出现错误审计、对象错配或未来越权缺陷。
- 利用前提：需要后台权限。
- 现有防护：实际模型加载仍依赖 `options.id`。
- 绕过/失败原因分析：就当前 `crud.edit()` 实现来看，尚不足以直接改写到 `COMMENT_B`，但 body.id 不应存在。

### 漏洞 2: 评论状态编辑的未授权越权担忧
- 结论：不存在
- 漏洞等级：低
- 漏洞原理：该接口允许后台修改评论状态，但访问前必须通过 `mw.authAdminApi` 与 API 权限检查。
- 漏洞触发数据流：`PUT -> authAdminApi -> api.comments.edit -> models.Comment.edit`。
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/comments/COMMENT_A HTTP/1.1
Content-Type: application/json

{
  "comments": [{
    "id": "COMMENT_A",
    "status": "deleted"
  }]
}
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/comments/COMMENT_A' \
  -X PUT \
  -H 'Content-Type: application/json' \
  -H 'Cookie: ghost-admin-api-session=REDACTED' \
  --data '{"comments":[{"id":"COMMENT_A","status":"deleted"}]}'
```
- 影响：这是后台正常管理能力。
- 利用前提：需要后台权限。
- 现有防护：后台认证、权限系统、状态字段枚举。
- 绕过/失败原因分析：未发现未授权越权路径。

## 5. 待验证点
- 是否存在事件钩子、审计日志或序列化逻辑会错误地信任 body 中的 `id`。
- 前端调用方是否始终传递与路径一致的 `comments[0].id`。

## 6. 结论
该接口未显示出直接注入或未授权写入问题，但存在一个值得修正的实现缺陷：路径参数 `id` 与 body 中的 `comments[0].id` 同时存在，而真正更新对象只应保留一个权威来源。建议删除 body.id 依赖，统一只使用路由参数。
