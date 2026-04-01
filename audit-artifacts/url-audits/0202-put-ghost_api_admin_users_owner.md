# 接口审计报告

## 1. 审计入口
- 审计函数：`api.users.transferOwnership`
- 路由/URL：`PUT /ghost/api/admin/users/owner`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:101`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求体 | `owner[0].id` | `frame.data.owner[0].id` | 用户 ID | 是 | 新 owner 目标 |
| 请求头 | `Authorization` | 管理鉴权链 | `Ghost <jwt>` | 是 | token 或 session |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由定义于 `routes.js:101`：`router.put('/users/owner', mw.authAdminApi, http(api.users.transferOwnership))`。
2. `tokenPermissionCheck` 对 staff token 显式阻断该路由；integration token 也不在 allowlist。
3. endpoint `users.js`：
   - `permissions(frame)` 先取 `Owner` 角色，再调用 `permissionsService.canThis(...).assign.role(ownerRole)`
   - `query(frame)` 调用 `models.User.transferOwnership(frame.data.owner[0], frame.options)`
4. `models.User.transferOwnership()`：
   - 验证当前调用者本身确为 Owner
   - 读取目标用户，要求其拥有 `Administrator` 角色且 `status === active`
   - 将当前 owner 降为 admin，把目标 admin 升为 owner
5. 权限链相对明确，没有看到 integration/staff token 误放行。

## 4. 漏洞列表

未发现基于当前静态代码可确认的高危授权绕过。

### 漏洞 1: 该接口是所有权转移入口，错误审计或会话保护不足会导致全站控制权变更
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口本身没有明显逻辑漏洞，但它是“全站最高权限转移”操作。一旦后台 owner 会话被接管或存在后台 XSS，此接口会成为极高价值的持久化控制步骤。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/users/owner` -> `mw.authAdminApi` -> `permissionsService.canThis(...).assign.role(ownerRole)` -> `models.User.transferOwnership(...)`
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/users/owner HTTP/1.1
Host: target
Authorization: Ghost <owner-session-or-token>
Content-Type: application/json

{
  "owner": [{"id":"<administrator-user-id>"}]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -s -X PUT \
  -H 'Authorization: Ghost <owner-token>' \
  -H 'Content-Type: application/json' \
  -d '{"owner":[{"id":"<administrator-user-id>"}]}' \
  https://target/ghost/api/admin/users/owner
```
- 影响：
  完成全站控制权转移。
- 利用前提：
  需要 owner 级后台身份。
- 现有防护：
  Owner 身份校验；staff token 显式阻断。
- 绕过/失败原因分析：
  当前静态代码未见明显越权路径。

## 5. 待验证点
- owner 会话是否还需要二次确认或验证码。
- 审计日志是否足够明确记录 ownership transfer。

## 6. 结论
代码层面权限检查相对严谨，主要风险在于它是极高价值管理操作，应重点依赖上游会话安全。
