# 接口审计报告

## 1. 审计入口
- 审计函数：`api.members.edit`
- 路由/URL：`PUT /ghost/api/admin/members/:id`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):147
  - [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):130
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | Member ID | 是 | 目标 member 主键 |
| 请求体 | `members[0].email` | JSON body | string | 是 | 可修改绑定邮箱 |
| 请求体 | `members[0].name/note/subscribed` | JSON body | mixed | 是 | 普通 profile 字段 |
| 请求体 | `members[0].labels` | JSON body | string/object array | 是 | serializer 会标准化 |
| 请求体 | `members[0].tiers/products` | JSON body | array | 是 | 可能影响会员权益 |
| 请求体 | `members[0].newsletters` | JSON body | array | 是 | 影响订阅状态 |
| 请求体 | `members[0].comped` | JSON body | bool | 是 | service 层有专门处理 |
| 请求体 | `members[0].email_disabled` / `transient_id` | JSON body | mixed | 是 | repository 更新白名单包含这两个字段 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 可用 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):147 注册：`router.put('/members/:id', mw.authAdminApi, http(api.members.edit));`
2. `tokenPermissionCheck` 在 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):59 对 `members PUT` 放行 integration token。
3. 输入 serializer 在 [input/members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/input/members.js):76：
   - 把 `labels` 字符串项转为 `{name}` 对象
   - 把 `tiers` 映射为 `products`
4. endpoint `api.members.edit` 在 [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):130：
   - 校验 `options.id` 必填
   - 调用 `memberBREADService.edit(frame.data.members[0], frame.options)`
5. `memberBREADService.edit()` 在 [member-bread-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/services/member-bread-service.js):353：
   - 如果提交了 `email`，先查询 suppression list 并同步更新 `email_disabled`
   - 调用 `memberRepository.update(data, options)`
   - 若 `data.comped` 为布尔值，则额外触发 `setComplimentarySubscription()` 或 `removeComplimentarySubscription()`
6. `memberRepository.update()` 在 [member-repository.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/repositories/member-repository.js):499，会从入参挑选并持久化：
   - `email`
   - `name`
   - `note`
   - `subscribed`
   - `labels`
   - `products`
   - `newsletters`
   - `enable_comment_notifications`
   - `email_disabled`
   - `transient_id`
7. 返回阶段会再次调用 `read()`，因此响应中会带回完整 member 视图。

## 4. 漏洞列表

### 漏洞 1: integration token 可任意修改 member 邮箱、权益和营销状态
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `members PUT` 被 integration token allowlist 放行，而修改路径不仅能改展示性字段，还能更新邮箱、newsletter、tiers/products、`email_disabled` 等关键状态。泄露的集成 token 因此具备对任意 member 进行账户资料篡改和权益调整的能力。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/members/:id`
  -> `tokenPermissionCheck` 放行 `members PUT`
  -> `api.members.edit`
  -> `memberBREADService.edit`
  -> `memberRepository.update`
  -> 返回更新后的完整 member
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/members/64f0123456789abcdef0123 HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
Content-Type: application/json

{
  "members": [{
    "email": "attacker-controlled@example.com",
    "newsletters": [],
    "subscribed": false
  }]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X PUT \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  -H 'Content-Type: application/json' \
  'https://target/ghost/api/admin/members/64f0123456789abcdef0123' \
  --data '{"members":[{"email":"attacker-controlled@example.com","newsletters":[],"subscribed":false}]}'
```
- 影响：
  可导致 member 账户绑定邮箱被劫持、营销状态被篡改、权益被错误调整，后续还能结合 magic link 登录链条实现账户接管。
- 利用前提：
  需要有效 integration token 或后台管理员会话。
- 现有防护：
  需要通过 Admin API 鉴权；邮箱唯一约束仍然存在。
- 绕过/失败原因分析：
  防护核心问题仍是权限模型过宽，而不是字段缺少语法校验。

### 漏洞 2: 存在高风险 mass-assignment 面，`comped` / `transient_id` 等字段值得优先验证
- 结论：待验证
- 漏洞等级：中高
- 漏洞原理：
  `memberBREADService.edit()` 会对 `data.comped` 做订阅层副作用处理，而 `memberRepository.update()` 的白名单还包含 `transient_id`。如果上层 JSON schema 未阻断这些字段，则调用方可能借由一次 member 编辑完成：
  - 授予或移除 complimentary 权益
  - 强制轮换或指定 `transient_id`，影响现有 session 语义
- 漏洞触发数据流：
  body
  -> `api.members.edit`
  -> `memberBREADService.edit(data, options)`
  -> `memberRepository.update(...transient_id...)`
  -> `setComplimentarySubscription/removeComplimentarySubscription`
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/members/64f0123456789abcdef0123 HTTP/1.1
Host: target
Authorization: Ghost TOKEN
Content-Type: application/json

{
  "members": [{
    "comped": true,
    "transient_id": "attacker-chosen-session-marker"
  }]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X PUT \
  -H 'Authorization: Ghost TOKEN' \
  -H 'Content-Type: application/json' \
  'https://target/ghost/api/admin/members/64f0123456789abcdef0123' \
  --data '{"members":[{"comped":true,"transient_id":"attacker-chosen-session-marker"}]}'
```
- 影响：
  若验证成立，攻击者可直接修改会员权益或干扰登录会话状态，影响面从营销篡改扩大到计费与认证链。
- 利用前提：
  需要这些字段未被上层 schema 丢弃或拒绝。
- 现有防护：
  代码中未在 endpoint 层显式列出这些字段，但仍有 service/repository 消费路径。
- 绕过/失败原因分析：
  该风险取决于 JSON schema 对额外字段的处理策略，建议运行时验证。

## 5. 待验证点
- `comped` 是否能经由 `PUT /members/:id` 实际落到 service 副作用逻辑。
- `transient_id` 是否会被 schema 接受，以及是否会影响现有 member session。

## 6. 结论
这是一个高影响写接口。已确认的核心问题是 integration token 对任意 member 变更权限过宽；同时代码路径里还存在 `comped`、`transient_id` 这类高风险字段，值得做运行时验证。
