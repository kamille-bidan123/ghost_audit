# 接口审计报告

## 1. 审计入口
- 审计函数：`api.members.deleteEmailSuppression`
- 路由/URL：`DELETE /ghost/api/admin/members/:id/suppression`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):150
  - [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):515
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | Member ID | 是 | 目标 member |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 可用 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):150 注册：`router.del('/members/:id/suppression', mw.authAdminApi, http(api.members.deleteEmailSuppression));`
2. `tokenPermissionCheck` 对 `members DELETE` 放行 integration token，因此该接口在路由层面可被集成 token 调用。
3. endpoint 在 [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):515：
   - 先通过 `memberBREADService.read({id})` 读取目标 member 获取 email
   - 调用 `emailSuppressionList.removeEmail(member.email)`
   - 再调用 `memberBREADService.edit({email_disabled:false}, {id})`
4. 该接口因此会同时完成两件状态变更：
   - 从 suppression list 移除邮箱
   - 重新启用该 member 的邮件投递

## 4. 漏洞列表

### 漏洞 1: integration token 可为任意 member 恢复邮件投递
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  suppression list 通常用于处理退信、投诉、滥发风险或人工封禁邮箱。当前接口仅因资源名前缀是 `members` 就被 integration token 的 `DELETE` allowlist 放行，导致外部集成一旦失陷即可批量恢复被抑制邮箱。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/members/:id/suppression`
  -> `tokenPermissionCheck` 放行 `members DELETE`
  -> `memberBREADService.read`
  -> `emailSuppressionList.removeEmail(member.email)`
  -> `memberBREADService.edit({email_disabled:false})`
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/members/64f0123456789abcdef0123/suppression HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X DELETE \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/members/64f0123456789abcdef0123/suppression'
```
- 影响：
  可让本应停止投递的邮箱重新进入营销和事务邮件通道，带来投诉、退信、送达率和合规风险。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  需要先通过 Admin API 鉴权；member 必须存在。
- 绕过/失败原因分析：
  问题仍是权限模型，而不是输入验证缺失。

### 漏洞 2: suppression 移除与 `email_disabled=false` 重新启用是分步执行，存在状态不一致窗口
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  代码先移除 suppression，再修改 member 的 `email_disabled`。如果第二步失败，可能出现 suppression 已移除但 member 标志仍未同步的状态，或者反之。这类分步更新在批量自动化场景中容易导致投递状态与 UI 状态不一致。
- 漏洞触发数据流：
  `removeEmail(member.email)` 成功
  -> `memberBREADService.edit({email_disabled:false})`
  -> 任一步异常导致状态不一致
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/members/64f0123456789abcdef0123/suppression HTTP/1.1
Host: target
Authorization: Ghost TOKEN
```
- 漏洞利用脚本或命令行：
```bash
seq 1 20 | xargs -I{} -n1 -P8 curl -s -X DELETE \
  -H 'Authorization: Ghost TOKEN' \
  'https://target/ghost/api/admin/members/64f0123456789abcdef0123/suppression'
```
- 影响：
  会增加投递状态漂移和审计困难，尤其在并发和失败重试场景下。
- 利用前提：
  需要存在运行时异常、竞态或重复请求。
- 现有防护：
  失败时会抛错，但代码未见事务包裹。
- 绕过/失败原因分析：
  这是业务一致性问题，不一定稳定构成外部可利用漏洞，但值得记录。

## 5. 待验证点
- `removeEmail()` 是否天然幂等。
- 失败场景下 suppression list 与 `email_disabled` 的实际回滚语义。

## 6. 结论
该接口本质上是“重新允许向目标邮箱发信”的高影响操作。已确认的主要问题是 integration token 可调用；此外还存在分步更新带来的业务一致性风险。
