# 接口审计报告

## 1. 审计入口
- 审计函数：`api.labels.browse`
- 路由/URL：`GET /ghost/api/admin/labels`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L180)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 允许 `GET` |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 查询参数 | `include` | `req.query.include` | string | 是 | 仅允许 `count.members` |
| 查询参数 | `filter` | `req.query.filter` | string | 是 | 标签过滤 |
| 查询参数 | `fields` | `req.query.fields` | CSV/string | 是 | 返回列筛选 |
| 查询参数 | `limit` | `req.query.limit` | number/string | 是 | 分页大小 |
| 查询参数 | `order` | `req.query.order` | string | 是 | 排序 |
| 查询参数 | `page` | `req.query.page` | number | 是 | 分页 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L180) 注册为 `GET /ghost/api/admin/labels`。
2. `tokenPermissionCheck` 明确允许 integration token 访问 `labels: ['GET','PUT','DELETE','POST']`，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js#L53)。
3. 控制器 [labels.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/labels.js#L16) 允许 `include/filter/fields/limit/order/page`。
4. `include` 仅允许 `count.members`，随后 `browse.query(frame)` 调用 `models.Label.findPage(frame.options)`。
5. `Label.countRelations()` 位于 [label.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/label.js#L93)，会额外拼出每个 label 关联的 member 数量。
6. 这些 label 会在会员分组、导入、newsletter 受众过滤等后续业务里作为受众分段原语被复用。

## 4. 漏洞列表

### 漏洞 1: integration token 可读取完整标签分段信息
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `labels` 被放进 integration token allowlist，任意泄露的 integration token 都可以枚举全部 label，并通过 `include=count.members` 读取每个分组对应的会员数量。由于 label 是 newsletter 受众、member segmentation 和若干 links/notifications 逻辑的基础元数据，这会暴露站点受众建模结构。
- 漏洞触发数据流：
  `GET /ghost/api/admin/labels`
  -> `mw.authAdminApi`
  -> `tokenPermissionCheck(allow labels GET)`
  -> `api.labels.browse`
  -> `models.Label.findPage`
  -> `countRelations.members`
  -> 返回标签名称、slug、member 计数
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/labels?include=count.members HTTP/1.1
Host: target
Authorization: Ghost <valid-integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <valid-integration-token>' \
  'https://target/ghost/api/admin/labels?include=count.members'
```
- 影响：
  可泄露站点会员分层和受众标签结构，辅助商业情报与精准攻击。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  仅后台令牌或会话可访问；`include` 范围受限。
- 修复建议：
  评估是否真有必要向 integration token 暴露 label 计数；必要时拆分为更小权限。

## 5. 待验证点
- 需要确认 integration token 默认是否真的被第三方广泛长期持有。
- 需要确认 label 名称是否被用于任何前端 HTML 上下文且未转义；这个接口本身只是读取。

## 6. 结论
该接口没有直接注入问题，但存在一个明确的数据最小化问题：integration token 可以读取完整的标签分段元数据。
