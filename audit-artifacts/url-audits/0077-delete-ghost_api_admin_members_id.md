# 接口审计报告

## 1. 审计入口
- 审计函数：`api.members.destroy`
- 路由/URL：`DELETE /ghost/api/admin/members/:id`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):148
  - [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):281
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `frame.options.id` | member id | 是 | 目标 member |
| 查询参数 | `cancel` | `frame.options.cancel` | bool/string | 是 | 是否取消 Stripe 订阅 |
| 请求头 | `Authorization` | 管理 API 鉴权 | token | 是 | integration token 可用 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):148 注册：`router.del('/members/:id', mw.authAdminApi, http(api.members.destroy));`
2. integration token 对 `members DELETE` 被 allowlist 放行，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):48。
3. endpoint 在 [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):281，调用：
   `membersService.api.members.destroy({id: frame.options.id}, {...frame.options, require: true, cancelStripeSubscriptions: frame.options.cancel})`
4. repository 在 [member-repository.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/repositories/member-repository.js):778：
   - 先查 member
   - 若 `options.cancelStripeSubscriptions` 为真，则遍历 stripeSubscriptions 调用 `_stripeAPIService.cancelSubscription(...)`
   - 记录 paid subscription event
   - 最后执行 `_Member.destroy({id: data.id}, options)`
5. 该接口因此是“删除 member + 可选取消 Stripe 订阅”的高影响操作。

## 4. 漏洞列表

### 漏洞 1: integration token 可删除任意 member，并可选择性取消 Stripe 订阅
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `members DELETE` 对 integration token 开放。调用者不只可删除 member，还可通过 `cancel` 参数控制是否同步取消 Stripe 订阅。这使泄露的 integration token 具备直接破坏账户和计费状态的能力。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/members/:id?cancel=true` -> `tokenPermissionCheck` 放行 -> `api.members.destroy` -> `memberRepository.destroy()` -> 可选 `cancelSubscription` -> `_Member.destroy`
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/members/<id>?cancel=true HTTP/1.1
Host: target
Authorization: Ghost <integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X DELETE \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/members/<id>?cancel=true'
```
- 影响：
  可删除 member 记录并终止其订阅，造成直接业务损失。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  需要认证；`cancel` 仅是可选参数。
- 绕过/失败原因分析：
  不需要绕过，权限模型本身允许。

### 漏洞 2: `cancel` 行为可控，存在删除与计费状态不一致的运维误用面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  删除 member 是否同步取消 Stripe 订阅完全由 `cancel` 控制。错误调用可能导致：
  - `cancel=false`：Ghost 删除 member，但 Stripe 仍在收费
  - `cancel=true`：立即取消有效订阅
  这属于高影响业务一致性面。
- 漏洞触发数据流：
  query `cancel` -> `api.members.destroy` -> `cancelStripeSubscriptions: frame.options.cancel` -> repository 分支
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/members/<id>?cancel=false HTTP/1.1
Host: target
Authorization: Ghost <token>
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X DELETE \
  -H 'Authorization: Ghost TOKEN' \
  'https://target/ghost/api/admin/members/<id>?cancel=false'
```
- 影响：
  容易造成计费与成员状态脱钩，属于敏感运维操作设计风险。
- 利用前提：
  需要删除权限。
- 现有防护：
  当前未见更细粒度确认或双重校验。
- 绕过/失败原因分析：
  不是传统漏洞绕过，而是高危 destructive action 的接口设计问题。

## 5. 待验证点
- integration token 在运行态是否真的能通过 endpoint 权限检查。
- `cancel` 的默认值和 UI 调用习惯。

## 6. 结论
这是高风险 destructive 接口。最突出的问题是 integration token 权限过宽，以及 `cancel` 对订阅状态的高影响控制。
