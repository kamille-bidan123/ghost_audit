# 接口审计报告

## 1. 审计入口
- 审计函数：`api.actions.browse`
- 路由/URL：`GET /ghost/api/admin/actions`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:348`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `page` | `frame.options.page` | 整数 | 是 | 分页 |
| 查询参数 | `limit` | `frame.options.limit` | 整数 | 是 | 分页 |
| 查询参数 | `fields` | `frame.options.fields` | 字符串 | 是 | 字段选择 |
| 查询参数 | `include` | `frame.options.include` | 字符串 | 是 | 关联加载 |
| 查询参数 | `filter` | `frame.options.filter` | NQL 字符串 | 是 | 进入 `findPage` |
| 请求头 | `Authorization` | 管理鉴权链 | `Ghost <jwt>` | 是 | token 或 session |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由定义于 `routes.js:348`：`router.get('/actions', mw.authAdminApi, http(api.actions.browse))`。
2. `mw.authAdminApi` 见 `ghost/core/core/server/web/api/endpoints/admin/middleware.js`，会执行后台认证、授权、CORS、Host 重定向与 `tokenPermissionCheck`。
3. `tokenPermissionCheck` 对 integration token 允许 `actions: ['GET']`，因此第三方 integration token 可访问此接口。
4. endpoint 见 `ghost/core/core/server/api/endpoints/actions.js`，允许 `page/limit/fields/include/filter` 五类外部参数，直接调用 `models.Action.findPage(frame.options)`。
5. 该接口的核心风险不在请求即时外联，而在于“后台审计/动作日志”是否被超出最小权限的 token 读取。

## 4. 漏洞列表

### 漏洞 1: integration token 可读取后台动作日志，存在审计信息过度暴露
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  路由层明确允许 integration token 访问 `/actions`。动作日志通常用于记录后台敏感操作轨迹，若第三方集成或泄露的 integration token 可以读取，会暴露管理行为、操作节奏和对象标识。
- 漏洞触发数据流：
  `GET /ghost/api/admin/actions` -> `mw.authAdminApi` -> `tokenPermissionCheck(actions GET 放行)` -> `api.actions.browse` -> `models.Action.findPage(frame.options)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/actions?limit=15&filter=resource_type:post HTTP/1.1
Host: target
Authorization: Ghost <integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -sG \
  -H 'Authorization: Ghost <integration-token>' \
  --data-urlencode 'limit=15' \
  --data-urlencode 'filter=resource_type:post' \
  https://target/ghost/api/admin/actions
```
- 影响：
  泄露后台操作记录，可辅助定向攻击、运营行为分析与对象枚举。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  后台鉴权链。
- 绕过/失败原因分析：
  不需要绕过；问题来自 token 权限设计过宽。

### 漏洞 2: `filter` 直达分页查询，存在待验证的高复杂度查询滥用面
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  `filter` 未在 endpoint 本地约束，直接传给 `findPage`。若底层 NQL/ORM 对复杂过滤表达式缺少成本控制，可能形成高代价查询或过度枚举。
- 漏洞触发数据流：
  `req.query.filter` -> `frame.options.filter` -> `models.Action.findPage(frame.options)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/actions?limit=100&filter=(resource_type:post,resource_type:page)+(event:edited,event:added) HTTP/1.1
```
- 漏洞利用脚本或命令行：
```bash
curl -sG \
  -H 'Authorization: Ghost <token>' \
  --data-urlencode 'limit=100' \
  --data-urlencode 'filter=(resource_type:post,resource_type:page)+(event:edited,event:added)' \
  https://target/ghost/api/admin/actions
```
- 影响：
  更偏向资源消耗与信息枚举，不是已确认注入。
- 利用前提：
  需要有效后台身份。
- 现有防护：
  全局 `maxLimitCap`。
- 绕过/失败原因分析：
  是否成立取决于底层 `findPage` 和 NQL 实现。

## 5. 待验证点
- integration token 是否默认发放给外部系统，以及该接口返回的动作字段敏感度。
- `filter/include/fields` 在 `Action.findPage` 下的真实查询成本。

## 6. 结论
该接口没有明显的注入或 SSRF，但存在“审计日志对 integration token 暴露过宽”的权限设计风险。
