# 接口审计报告

## 1. 审计入口
- 审计函数：`api.roles.browse`
- 路由/URL：`GET /ghost/api/admin/roles`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):196
  - [ghost/core/core/server/api/endpoints/roles.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/roles.js):4
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `permissions` | query string | string | 是 | 仅允许 `assign` |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | `roles GET` 在 integration token allowlist 中 |

## 3. 数据流分析

1. 路由位于 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):196。
2. 控制器 [ghost/core/core/server/api/endpoints/roles.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/roles.js):4：
   - 接收可选 `permissions`
   - validation 只允许 `permissions=assign`
   - 直接调用 `models.Role.findAll(frame.options)`
3. 角色模型 [ghost/core/core/server/models/role.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/role.js) 定义了 `permissions`、`users`、`api_keys` 等关系。
4. `permissions=assign` 会驱动角色分配可见性逻辑，结合当前用户权限过滤可分配角色集合。
5. 在 admin middleware 中，integration token 对 `roles: ['GET']` 是放行的，因此该接口可被 integration token 调用。

## 4. 漏洞列表

### 漏洞 1: Integration token 可枚举角色体系，泄露后台权限模型和可分配边界
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `roles GET` 被 integration token allowlist 放行。攻击者拿到 token 后可以直接列出角色名称，并结合 `permissions=assign` 探测当前权限模型允许分配的角色集合。
- 漏洞触发数据流：
  `Authorization: Ghost <integration token>` -> `tokenPermissionCheck` 放行 `roles GET` -> `api.roles.browse` -> `Role.findAll()`
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/roles?permissions=assign HTTP/1.1
  Host: target
  Authorization: Ghost <integration-token>
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/roles?permissions=assign' \
    -H 'Authorization: Ghost INTEGRATION_TOKEN'
  ```
- 影响：
  泄露角色体系和权限分层，有助于后续横向移动和最小权限绕过尝试。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  需要鉴权；`permissions` 参数受白名单限制。
- 绕过/失败原因分析：
  问题是权限模型情报本身被 token 直接暴露。

### 漏洞 2: 角色列表接口属于低成本高价值枚举口，便于持续探测权限配置变更
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  接口读取成本低，但能直接反映站点角色体系。攻击者可以低频或高频轮询，监控 Owner/Admin/Super Editor 等角色可见性变化。
- 漏洞触发数据流：
  重复 `GET /roles` -> `Role.findAll()` -> 枚举结果返回。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/roles HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  watch -n 10 "curl -s 'https://target/ghost/api/admin/roles' -H 'Authorization: Ghost TOKEN' | sha256sum"
  ```
- 影响：
  提供后台权限配置变更情报。
- 利用前提：
  需要后台权限或 integration token。
- 现有防护：
  未见专门 rate limit。
- 绕过/失败原因分析：
  更多是侦察风险，不是高成本操作。

### 漏洞 3: `permissions=assign` 使接口兼具“权限探针”语义，便于枚举当前调用方的有效分配能力
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  通过 `permissions=assign`，接口不仅返回角色列表，还能反映“调用方现在能分配哪些角色”。这等于把权限检查结果转化成一个可编程探针。
- 漏洞触发数据流：
  `permissions=assign` -> `Role.findAll(frame.options)` -> 返回经分配能力过滤后的角色集合。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/roles?permissions=assign HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/roles?permissions=assign' \
    -H 'Authorization: Ghost TOKEN'
  ```
- 影响：
  让攻击者更容易测绘当前凭据的有效管理能力。
- 利用前提：
  需要接口访问权限。
- 现有防护：
  仅允许固定值 `assign`。
- 绕过/失败原因分析：
  这是功能设计带来的权限情报暴露。

## 5. 待验证点
- 需要抓取真实响应，确认是否返回完整 permission 关系。
- 需要确认不同 token/staff 角色看到的角色集合差异。

## 6. 结论
`GET /ghost/api/admin/roles` 不是高危写面，但它是权限模型枚举口，且 integration token 也能调用。作为侦察接口，它的价值高于表面看起来的“只是个角色列表”。
