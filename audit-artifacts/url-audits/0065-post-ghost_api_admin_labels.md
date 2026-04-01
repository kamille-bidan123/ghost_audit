# 接口审计报告

## 1. 审计入口
- 审计函数：`api.labels.add`
- 路由/URL：`POST /ghost/api/admin/labels`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L183)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 允许 `POST` |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| Body | `labels[0].name` | JSON Body | string | 是 | 标签显示名 |
| Body | `labels[0].slug` | JSON Body | string | 是 | 可省略，服务端会生成 |
| 查询参数 | `include` | `req.query.include` | string | 是 | 仅允许 `count.members` |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L183) 注册为 `POST /ghost/api/admin/labels`。
2. `tokenPermissionCheck` 允许 integration token 对 `labels` 发起 `POST`，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js#L53)。
3. 输入校验使用 [json-schema.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/validators/utils/json-schema.js#L10) 委托给 `@tryghost/admin-api-schema`，因此字段结构受 schema 约束。
4. 控制器 [labels.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/labels.js#L74) 直接调用 `models.Label.add(frame.data.labels[0], frame.options)`。
5. `Label.onSaving()` 位于 [label.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/label.js#L42)：
   - `name.trim()`
   - 若有 `slug` 变更或无 slug，则调用 `generateSlug(...)`
   - 自动规范化并检测重复
6. 新建的 label 会进入整个 member segmentation 生态，后续可被 member 导入、newsletter 过滤、links 统计或通知相关业务引用。

## 4. 漏洞列表

### 漏洞 1: integration token 可创建标签并影响会员分段/通讯受众
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `labels` 对 integration token 开放写入。一旦 integration token 泄露，攻击者即可创建任意标签，后续再配合 member 更新或受众过滤逻辑污染 newsletter、links 统计和 notifications 相关分段语义。这里的风险不是单接口直接越权读写 PII，而是“低摩擦写入分段原语”，会放大后续业务链影响。
- 漏洞触发数据流：
  `POST /ghost/api/admin/labels`
  -> `mw.authAdminApi`
  -> `tokenPermissionCheck(allow labels POST)`
  -> `api.labels.add`
  -> `models.Label.add`
  -> `Label.onSaving`
  -> 新标签持久化
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/labels HTTP/1.1
Host: target
Authorization: Ghost <valid-integration-token>
Content-Type: application/json

{
  "labels": [
    {
      "name": "vip-campaign-2026"
    }
  ]
}
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/labels' \
  -X POST \
  -H 'Authorization: Ghost <valid-integration-token>' \
  -H 'Content-Type: application/json' \
  --data '{"labels":[{"name":"vip-campaign-2026"}]}'
```
- 影响：
  可污染站点会员分段基础设施，为后续 newsletter targeting、批量操作和自动化流程制造错误上下文。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  后台鉴权；JSON schema 校验；slug 规范化；唯一约束。
- 修复建议：
  评估是否应收缩 integration token 对 `labels` 的写权限，至少拆分成更细粒度 scopes。

### 漏洞 2: 标签名属于下游内容注入源，当前接口提供原始写入口
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  该接口允许写入任意标签名，服务端只做 schema 校验和 trim，不做 HTML 清洗。标签名后续可能出现在后台 UI、newsletter 受众描述、links/notifications 关联视图或导出内容中。如果任一消费端使用危险渲染，`POST /labels` 就是原始持久化注入入口。
- 漏洞触发数据流：
  `POST /ghost/api/admin/labels`
  -> `api.labels.add`
  -> `models.Label.add`
  -> 标签名持久化
  -> 下游 UI / newsletter / notifications / links 消费标签名
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/labels HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
Content-Type: application/json

{
  "labels": [
    {
      "name": "\"><img src=x onerror=alert(1)>"
    }
  ]
}
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/labels' \
  -X POST \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  -H 'Content-Type: application/json' \
  --data '{"labels":[{"name":"\"><img src=x onerror=alert(1)>"}]}'
```
- 影响：
  若下游存在危险渲染，可能演变为存储型 XSS 或管理端内容污染。
- 利用前提：
  需要存在未转义消费点。
- 现有防护：
  当前接口层未见专门 HTML 清洗。
- 修复建议：
  在高风险消费端做统一转义；如业务允许，可对标签名字符集做更严格限制。

## 5. 待验证点
- 需要验证标签名在 admin-x、newsletter 受众选择器、notifications 相关 UI 中是否存在 `dangerouslySetInnerHTML` 或拼接 HTML。

## 6. 结论
这个接口的主要问题不是 CRUD 本身，而是 integration token 拥有写入标签这一分段原语的能力，同时标签名又是潜在的下游内容注入源。
