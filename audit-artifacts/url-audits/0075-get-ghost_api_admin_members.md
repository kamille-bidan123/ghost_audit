# 接口审计报告

## 1. 审计入口
- 审计函数：`api.members.browse`
- 路由/URL：`GET /ghost/api/admin/members`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):121
  - [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):31
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `limit` | `frame.options.limit` | int/string | 是 | browse 分页 |
| 查询参数 | `page` | `frame.options.page` | int | 是 | 分页 |
| 查询参数 | `filter` | `frame.options.filter` | NQL | 是 | member 过滤 |
| 查询参数 | `search` | `frame.options.search` | string | 是 | 搜索 |
| 查询参数 | `fields` | `frame.options.fields` | csv | 是 | 字段投影 |
| 查询参数 | `include` | `frame.options.include` | csv | 是 | 可带 `email_recipients/products/tiers` |
| 请求头 | `Authorization` | 管理 API 鉴权 | token | 是 | integration token 可用 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):121 注册：`router.get('/members', mw.authAdminApi, http(api.members.browse));`
2. integration token 对 `members GET` 被 allowlist 明确放行，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):48。
3. endpoint 在 [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):31，调用 `memberBREADService.browse(frame.options)`。
4. 输入序列化见 [input/members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/input/members.js):36：
   - 默认加 `withRelated=['labels']`
   - 把 `subscribed` 映射到 `newsletters.status`
   - 默认排序 `created_at DESC, id DESC`
5. `memberBREADService.browse()` 在 [member-bread-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/services/member-bread-service.js):464：
   - 强制追加大量 relation：`labels`、`stripeSubscriptions`、`products`、`newsletters`
   - 读取 suppression data
   - 为每个 member 生成 `unsubscribe_url`
6. 最终返回数据包含高价值 PII 和运营字段，例如 email、订阅、labels、suppression、unsubscribe_url 等，具体字段受序列化器和 model 输出影响。

## 4. 漏洞列表

### 漏洞 1: integration token 可批量读取高敏感 member 数据
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口不仅返回 member 基础资料，还会附加订阅、标签、newsletter、email suppression 与 `unsubscribe_url`。integration token 被允许调用后，第三方集成或泄露 token 可批量拉取大量会员敏感数据。
- 漏洞触发数据流：
  `GET /ghost/api/admin/members?...` -> `tokenPermissionCheck` 放行 -> `memberBREADService.browse()` -> 追加 subscriptions/newsletters/suppression/unsubscribe_url -> 返回分页结果
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/members?limit=100&page=1 HTTP/1.1
Host: target
Authorization: Ghost <integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/members?limit=100&page=1'
```
- 影响：
  可批量导出会员邮箱、订阅状态及行为相关信息，带来明显隐私和业务风险。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  需要认证；`limit` 会在 service 中被 cap 到 100。
- 绕过/失败原因分析：
  风险核心不在绕过，而在权限边界本身。

### 漏洞 2: `unsubscribe_url` 暴露扩大持有型退订链接泄露面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  browse 接口为每个 member 注入 `unsubscribe_url`。这类链接通常属于“持有即授权”设计。将其通过管理 API 批量暴露给 integration token，会显著扩大泄露面。
- 漏洞触发数据流：
  `memberBREADService.browse()` -> `settingsHelpers.createUnsubscribeUrl(member.uuid)` -> 返回给调用方
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/members?fields=email,name HTTP/1.1
Host: target
Authorization: Ghost <integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/members?limit=10' | jq '.members[0].unsubscribe_url'
```
- 影响：
  若链接外泄，可用于未授权退订或成员偏好篡改。
- 利用前提：
  需要有效 token 或后台权限。
- 现有防护：
  当前未见单独屏蔽。
- 绕过/失败原因分析：
  如果业务必须返回该字段，应限制给更高权限主体而非通用 integration token。

## 5. 待验证点
- integration token 实际调用该接口时返回字段的完整集合。
- 前端或第三方集成是否真的需要 `unsubscribe_url` 与 suppression 信息。

## 6. 结论
这是一个高敏感数据读取接口。当前最突出的问题是 integration token 可读范围过宽，已超出“普通集成读取”应有边界。
