# 接口审计报告

## 1. 审计入口
- 审计函数：`api.members.read`
- 路由/URL：`GET /ghost/api/admin/members/:id`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):146
  - [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):67
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | Member ID | 是 | 目标 member 主键 |
| 查询参数 | `include` | Query string | string | 是 | 允许 `email_recipients/products/tiers` |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | 可为 integration token |
| Cookie | `ghost-admin-api-session` | Header | session cookie | 是 | 后台会话模式 |
| 来源头 | `Origin` / `Referrer` | Header | URL | 是 | session 模式下参与来源校验 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):146 注册：`router.get('/members/:id', mw.authAdminApi, http(api.members.read));`
2. `mw.authAdminApi` 调用 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js) 中的 `tokenPermissionCheck`。该 allowlist 对 `members` 资源开放 `GET`，因此 integration token 在路由层面会被放行。
3. endpoint `api.members.read` 在 [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):67：
   - 允许 `include`
   - 将路径参数 `id` 放入 `frame.data`
   - 调用 `membersService.api.memberBREADService.read(frame.data, frame.options)`
4. `memberBREADService.read()` 在 [member-bread-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/services/member-bread-service.js):221：
   - 无论调用方是否显式请求，默认附加 `labels`、`stripeSubscriptions`、`products`、`newsletters` 等关联
   - 调用 `memberRepository.get(data, {withRelated})`
   - 读取并拼装订阅、优惠、下一次支付信息、attribution
   - 额外查询邮箱 suppression 状态
   - 生成 `unsubscribe_url`
5. 输出 serializer 在 [output/members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/members.js):149，把下列敏感字段直接返回给客户端：
   - `email`
   - `geolocation`
   - `subscriptions`
   - `tiers`
   - `attribution`
   - `unsubscribe_url`
   - `commenting`
   - `email_suppression`

## 4. 漏洞列表

### 漏洞 1: integration token 可读取任意 member 的完整资料与订阅信息
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `GET /members/:id` 被纳入 `members GET` 的 integration token allowlist，而返回值不只是基础资料，还包含订阅、邮箱状态、地理位置、attribution、commenting 状态和 `unsubscribe_url`。一旦第三方集成 token 泄露，攻击者可枚举并读取高价值 member 数据。
- 漏洞触发数据流：
  `GET /ghost/api/admin/members/:id`
  -> `mw.authAdminApi`
  -> `tokenPermissionCheck` 放行 `members GET`
  -> `api.members.read`
  -> `memberBREADService.read`
  -> `memberRepository.get + emailSuppressionList + createUnsubscribeUrl`
  -> serializer 返回完整 member JSON
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/members/64f0123456789abcdef0123?include=email_recipients HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/members/64f0123456789abcdef0123?include=email_recipients'
```
- 影响：
  可批量获取 member 画像、订阅状态、营销状态和高价值 bearer 链接，带来隐私泄露与后续账户攻击面。
- 利用前提：
  需要有效 integration token，或已窃取的后台会话。
- 现有防护：
  需要先通过 Admin API 鉴权。
- 绕过/失败原因分析：
  风险不在认证缺失，而在 token 权限模型将“集成同步”与“读取完整 member 档案”合并了。

### 漏洞 2: 返回 `unsubscribe_url`，增加持有即授权链接的泄露与滥用面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `memberBREADService.read()` 为每个 member 生成 `unsubscribe_url` 并由 serializer 原样返回。该 URL 属于“持有即授权”类型，一旦进入日志、监控平台、第三方集成或报错系统，攻击者可直接代替用户退订。
- 漏洞触发数据流：
  `member.uuid`
  -> `settingsHelpers.createUnsubscribeUrl(member.uuid)`
  -> `member.unsubscribe_url`
  -> `serializeMember()`
  -> API 响应
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/members/64f0123456789abcdef0123 HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
UNSUB_URL=$(curl -s \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/members/64f0123456789abcdef0123' | jq -r '.members[0].unsubscribe_url')

curl -i "$UNSUB_URL"
```
- 影响：
  可导致用户被静默退订、营销触达中断，也会扩大合规和隐私风险。
- 利用前提：
  能读取接口响应，或能访问转储/日志系统中的响应内容。
- 现有防护：
  需要先拿到管理面 token 或后台会话。
- 绕过/失败原因分析：
  即便 URL 本身无法用于登录，它仍然是一个 bearer-style 的状态变更入口。

## 5. 待验证点
- `include=email_recipients` 时返回字段是否还会额外暴露邮件发送与打开行为。
- integration token 是否能批量枚举 member ID 并稳定读取该接口。

## 6. 结论
这是一个高价值读接口。最主要的问题是 integration token 能读取过于完整的 member 视图，而响应中还包含 `unsubscribe_url` 这类 bearer 链接，导致数据泄露后的可利用性明显提升。
