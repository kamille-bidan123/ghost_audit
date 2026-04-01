# 接口审计报告

## 1. 审计入口
- 审计函数：`api.members.bulkDestroy`
- 路由/URL：`DELETE /ghost/api/admin/members`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):123
  - [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):310
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `all` | `frame.options.all` | bool | 是 | 全量删除开关 |
| 查询参数 | `filter` | `frame.options.filter` | NQL | 是 | 批量筛选条件 |
| 查询参数 | `search` | `frame.options.search` | string | 是 | 搜索条件 |
| 请求头 | `Authorization` | 管理 API 鉴权 | token | 是 | integration token 在路由 allowlist 中可用 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):123 注册：`router.del('/members', mw.authAdminApi, http(api.members.bulkDestroy));`
2. `tokenPermissionCheck` 对 integration token 允许 `members: ['GET','PUT','DELETE','POST']`，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):48。
3. endpoint 在 [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):310，权限为 `method: 'destroy'`，随后调用 `membersService.api.members.bulkDestroy(frame.options)`。
4. 输入序列化见 [input/members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/input/members.js):105，会对 `subscribed` 做 newsletter relation 映射。
5. repository 在 [member-repository.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/repositories/member-repository.js):820：
   - 要求 `filter/search/all` 至少存在一个
   - 通过 `getFilteredCollectionQuery(filterOptions)` 取全部 member id
   - 直接执行 `this._Member.bulkDestroy(memberIds)`
6. 该批量删除链路中没有看到类似单成员 `destroy()` 中的 `cancelStripeSubscriptions` 逻辑。

## 4. 漏洞列表

### 漏洞 1: integration token 可执行成员批量删除
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  路由级 `tokenPermissionCheck` 明确允许 integration token 对 `members` 发起 `DELETE`。这意味着第三方集成 token 一旦泄露，可直接对符合筛选条件的大量 member 执行删除。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/members?filter=...` -> `mw.authAdminApi` -> `tokenPermissionCheck` 放行 -> `api.members.bulkDestroy` -> `memberRepository.bulkDestroy()` -> `_Member.bulkDestroy(memberIds)`
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/members?filter=status%3Afree HTTP/1.1
Host: target
Authorization: Ghost <integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X DELETE \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/members?filter=status:free'
```
- 影响：
  可大规模删除 member 记录，造成业务中断、会员资产损失和用户关系破坏。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  需要认证；要求传入 `filter/search/all`。
- 绕过/失败原因分析：
  不需要绕过，权限模型本身允许。

### 漏洞 2: 批量删除路径未体现 Stripe 订阅取消，可能造成业务完整性问题
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  单成员 `destroy()` 支持 `cancelStripeSubscriptions`，但 `bulkDestroy()` 直接 `_Member.bulkDestroy(memberIds)`，当前代码未体现逐个取消 Stripe 订阅。若批量删除带付费状态 member，可能留下 Stripe 侧活跃订阅与 Ghost 侧成员记录不一致。
- 漏洞触发数据流：
  `DELETE /members?filter=...` -> `memberRepository.bulkDestroy()` -> `_Member.bulkDestroy(memberIds)`，无显式 `cancelSubscription` 路径
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/members?filter=status:-free HTTP/1.1
Host: target
Authorization: Ghost <valid-admin-or-integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X DELETE \
  -H 'Authorization: Ghost TOKEN' \
  'https://target/ghost/api/admin/members?filter=status:-free'
```
- 影响：
  可能导致计费、会员状态和 Stripe 记录不一致。
- 利用前提：
  目标集合中存在付费 member。
- 现有防护：
  当前静态代码未见显式补偿。
- 绕过/失败原因分析：
  若 `_Member.bulkDestroy` 或更底层钩子做了额外处理，则需运行态验证。

## 5. 待验证点
- integration token 调用该接口的实际响应。
- 对含 Stripe 订阅的 member 执行 bulk destroy 后，Stripe 侧是否保留活跃订阅。

## 6. 结论
这是一个高影响接口。最重要的问题是 integration token 权限过宽，其次是批量删除对 Stripe 业务状态的一致性风险。
