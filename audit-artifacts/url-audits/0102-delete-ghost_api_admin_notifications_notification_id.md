# 接口审计报告

## 1. 审计入口
- 审计函数：`api.notifications.destroy`
- 路由/URL：`DELETE /ghost/api/admin/notifications/:notification_id`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):237
  - [notifications.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/notifications.js):45
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `notification_id` | URL Path | notification id | 是 | 目标通知 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 不可用 |
| 当前用户 | `frame.user.id` | 认证上下文 | string | 间接受控 | 影响 `seenBy` |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):237 注册：`router.del('/notifications/:notification_id', mw.authAdminApi, http(api.notifications.destroy));`
2. `notifications` 不在 integration token allowlist 中。
3. endpoint 在 [notifications.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/notifications.js):45：
   - 要求 `notification_id`
   - 调用 `notifications.destroy({notificationId, user:{id}})`
   - 再通过 `settingsBREADService.edit` 持久化新的全局 notifications 数组
4. `Notifications.destroy()` 在 [notifications.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/notifications/notifications.js):177：
   - 找到目标通知
   - 若不可 dismissible 则拒绝
   - 若已 seen 则直接返回
   - 否则把该通知 `seen=true` 并将当前用户加入 `seenBy`

## 4. 漏洞列表

### 漏洞 1: 通知删除实际上是“标记已见”，可被滥用来隐藏关键后台提醒
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口不会真正删除通知，而是把通知标记为已见并写回 settings。后台会话被利用后，攻击者可快速把关键安全或运维提醒标记为已见，降低管理员察觉异常的概率。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/notifications/:id`
  -> `api.notifications.destroy`
  -> `notifications.destroy({notificationId, user})`
  -> `seen=true / seenBy.push(user.id)`
  -> `settingsBREADService.edit(key='notifications', value=allNotifications)`
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/notifications/64f0notif0123456789abcde HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X DELETE \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  'https://target/ghost/api/admin/notifications/64f0notif0123456789abcde'
```
- 影响：
  可掩盖重要升级、安全或系统异常提醒。
- 利用前提：
  需要后台会话或 staff token。
- 现有防护：
  integration token 被拒绝；不可 dismissible 通知不能被此接口隐藏。
- 绕过/失败原因分析：
  只要目标通知是 dismissible，就能被静默标记已见。

## 5. 待验证点
- 管理后台是否会对已 seen 但仍存在的安全通知提供其它告警入口。

## 6. 结论
该接口的风险在于后台提醒可被静默隐藏，不属于 integration token 面，但适合在后台会话失陷场景重点关注。
