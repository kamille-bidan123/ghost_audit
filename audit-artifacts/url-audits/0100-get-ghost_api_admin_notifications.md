# 接口审计报告

## 1. 审计入口
- 审计函数：`api.notifications.browse`
- 路由/URL：`GET /ghost/api/admin/notifications`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):235
  - [notifications.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/notifications.js):7
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | `notifications` 不在 integration allowlist |
| Cookie | `ghost-admin-api-session` | Header | session cookie | 是 | 后台会话 |
| 当前用户 | `frame.user.id` | 认证上下文 | string | 间接受控 | 影响 seen 过滤逻辑 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):235 注册：`router.get('/notifications', mw.authAdminApi, http(api.notifications.browse));`
2. `notifications` 不在 integration token allowlist 中，因此 integration token 会被路由层拒绝。
3. endpoint 在 [notifications.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/notifications.js):7：
   - 将 `frame.user.id` 传给 `notifications.browse({user:{id}})`
4. `Notifications.browse()` 在 [notifications.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/notifications/notifications.js):66：
   - 从 settings cache 读取全局 notifications
   - 依据 `seenBy`/`seen` 和版本号过滤
   - 返回当前用户未见或当前版本相关的通知

## 4. 漏洞列表

### 漏洞 1: 通知接口暴露站点内部状态与版本更新情报
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  通知列表可能包含版本更新、安全公告和内部提醒。虽然 integration token 不可达，但后台会话或 staff token 泄露后，攻击者可借此获取目标站点的运营和版本状态情报。
- 漏洞触发数据流：
  `GET /ghost/api/admin/notifications`
  -> `api.notifications.browse`
  -> `notifications.fetchAllNotifications()`
  -> `browse({user})` 过滤 `seenBy/createdAtVersion`
  -> 返回通知列表
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/notifications HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  'https://target/ghost/api/admin/notifications'
```
- 影响：
  可暴露版本升级、安全公告与运营提醒，为后续攻击提供情报。
- 利用前提：
  需要后台会话或 staff token。
- 现有防护：
  integration token 被拒绝。
- 绕过/失败原因分析：
  风险主要是后台情报价值。

## 5. 待验证点
- 返回通知中是否含站点 URL、版本号或更详细的系统状态。

## 6. 结论
该接口的风险集中在后台情报暴露，不属于 integration token 面，但对被窃取的后台会话仍有价值。
