# 接口审计报告

## 1. 审计入口
- 审计函数：`api.labels.read`
- 路由/URL：`GET /ghost/api/admin/labels/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L181)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | label 主键 |
| 查询参数 | `include` | `req.query.include` | string | 是 | 仅允许 `count.members` |
| 查询参数 | `filter` | `req.query.filter` | string | 是 | 附加过滤 |
| 查询参数 | `fields` | `req.query.fields` | CSV/string | 是 | 返回列筛选 |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 允许 `GET` |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L181) 注册为 `GET /ghost/api/admin/labels/:id`。
2. `tokenPermissionCheck` 对 integration token 开放 `labels GET`。
3. 控制器 [labels.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/labels.js#L41) 允许 `id`、`include`、`filter`、`fields`。
4. `read.query(frame)` 调用 `models.Label.findOne(frame.data, frame.options)`；找不到则抛 `Label not found.`。
5. 若 `include=count.members`，模型层会执行 `countRelations.members` 聚合查询。

## 4. 漏洞列表

### 漏洞 1: integration token 可读取单个标签及其 member 计数
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  该接口向 integration token 暴露标签元数据和 member 数量。对于泄露的 integration token，这能帮助攻击者精准确认特定受众分组是否存在，以及其规模。
- 漏洞触发数据流：
  `GET /ghost/api/admin/labels/:id`
  -> `mw.authAdminApi`
  -> `tokenPermissionCheck(allow labels GET)`
  -> `api.labels.read`
  -> `models.Label.findOne`
  -> 可选 `countRelations.members`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/labels/6645f31c9c8d3a0012345678?include=count.members HTTP/1.1
Host: target
Authorization: Ghost <valid-integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <valid-integration-token>' \
  'https://target/ghost/api/admin/labels/6645f31c9c8d3a0012345678?include=count.members'
```
- 影响：
  泄露单个分组的存在性与规模。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  后台鉴权；`include` 白名单。
- 修复建议：
  若无强需求，可缩小 integration token 对 label 读取的暴露面。

## 5. 待验证点
- 需要确认 label 名称在消费端是否存在未转义渲染；接口本身只返回 JSON。

## 6. 结论
这是一个低风险但真实存在的数据最小化问题，核心在于 integration token 的读取范围偏宽。
