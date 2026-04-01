# 接口审计报告

## 1. 审计入口
- 审计函数：`api.authentication.updateSetup`
- 路由/URL：`PUT /ghost/api/admin/authentication/setup`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:291`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求体 | `setup[0].name` | JSON Body | 字符串 | 是 | 用于更新 owner |
| 请求体 | `setup[0].email` | JSON Body | Email 字符串 | 是 | 用于更新 owner |
| 请求体 | `setup[0].password` | JSON Body | 字符串 | 是 | 用于更新 owner |
| 请求体 | `setup[0].blogTitle` | JSON Body | 字符串 | 是 | 写入设置 |
| 认证头 | `Authorization` | Header | `Ghost <jwt>` | 是 | 可能是 Admin API token |
| Cookie | `ghost-admin-api-session` | Header | Session Cookie | 是 | 后台会话 |
| 来源头 | `Origin` / `Referrer` | Header | URL | 是 | Session CSRF 保护依赖 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):291 注册为 `PUT /ghost/api/admin/authentication/setup`，中间件为 `mw.authAdminApi`。
2. `mw.authAdminApi` 调用链见 [ghost/core/core/server/web/api/endpoints/admin/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):98，支持：
   - Admin session
   - Staff/Admin API token
3. endpoint 校验在 [ghost/core/core/server/api/endpoints/utils/validators/input/setup.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/validators/input/setup.js):9 的 `updateSetup()`，只检查 `frame.options.context.user` 是否存在。
4. 真正的权限检查在 [ghost/core/core/server/api/endpoints/authentication.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/authentication.js):83 的 `updateSetup.permissions`：
   - 查询 `Owner` 用户
   - 比较 `owner.id !== frame.options.context.user`
   - 非 owner 则抛 `NoPermissionError`
5. 业务逻辑随后：
   - `auth.setup.assertSetupCompleted(true)()`
   - 组装 `setupDetails`
   - `auth.setup.setupUser(setupDetails)`
   - `auth.setup.doSettings(data, api.settings)`
6. 这意味着该接口是“已 setup 后由 owner 再次执行 setup 相关信息更新”的特殊通道。
7. 敏感操作点：
   - 更新 owner 用户信息
   - 更新站点标题等设置

## 4. 漏洞列表

### 漏洞 1: staff token / 非 owner 调用是否会在某些上下文下绕过 owner 检查
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  endpoint 层确实有 `owner.id === frame.options.context.user` 的检查，看起来可以阻止非 owner 用户。但该接口同时允许通过 `mw.authAdminApi` 使用 API token 进入。静态代码未完全展开 `frame.options.context.user` 在不同 token 类型下的构造方式，因此需要验证 staff token、integration token、session 用户是否都能正确落到 owner 检查分支。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/authentication/setup`
  -> `mw.authAdminApi`
  -> `api.authentication.updateSetup.permissions`
  -> 比较 `Owner.id` 与 `frame.options.context.user`
  -> 决定是否允许更新 owner/setup 信息
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/authentication/setup HTTP/1.1
Host: target
Authorization: Ghost STAFF_OR_ADMIN_TOKEN
Content-Type: application/json

{
  "setup": [{
    "name": "new-name",
    "email": "owner@example.com",
    "password": "NewPassw0rd!",
    "blogTitle": "Renamed"
  }]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/authentication/setup' \
  -X PUT \
  -H 'Authorization: Ghost REDACTED' \
  -H 'Content-Type: application/json' \
  -d '{
    "setup": [{
      "name": "new-name",
      "email": "owner@example.com",
      "password": "NewPassw0rd!",
      "blogTitle": "Renamed"
    }]
  }'
```
- 影响：
  若 owner 检查可被错误上下文绕过，攻击者可修改 owner 账户与站点关键设置。
- 利用前提：
  需要能通过 `mw.authAdminApi`。
- 现有防护：
  Session/Auth token 校验，owner ID 比对。
- 绕过/失败原因分析：
  从当前代码表面看，绕过难度较高；该项主要是运行态权限验证点。

## 5. 待验证点
- Session 用户、staff token、integration token 调用此接口时，`frame.options.context.user` 的真实值。
- Ghost 权限系统对该接口的 `permissions` 和 `mw.authAdminApi` 组合是否存在意外边界。

## 6. 结论
当前静态分析未发现明确漏洞。这个接口的关键安全性主要依赖 owner 身份检查是否在所有认证方式下都生效，建议保留为权限验证测试点。
