# 接口审计报告

## 1. 审计入口
- 审计函数：`api.slack.sendTest`
- 路由/URL：`POST /ghost/api/admin/slack/test`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):259
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | 后台 token |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 配置项 | `slack_url` | `settingsCache.get('slack_url')` | URL 字符串 | 间接可控 | 由后台设置决定，是真实外联目标 |
| 配置项 | `slack_username` | `settingsCache.get('slack_username')` | 字符串 | 间接可控 | 影响发往 Slack 的 payload |
| 站点设置 | `title` | `settingsCache.get('title')` | 字符串 | 间接可控 | 进入外发消息文本 |

## 3. 数据流分析
1. 路由定义位于 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):259：
   `router.post('/slack/test', mw.authAdminApi, http(api.slack.sendTest));`
2. 请求首先经过 `mw.authAdminApi`，要求后台 session 或 Admin API token。
3. endpoint 位于 [slack.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/slack.js)：
   - 无请求体处理
   - 直接执行 `events.emit('slack.test')`
4. 事件监听器注册在 [slack.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/slack.js)：
   - `listen()` 中把 `slack.test` 绑定到 `slackTestPing`
   - `slackTestPing()` 调用 `ping({message: '...test notification...'})`
5. `ping()` 会读取 `settingsCache` 中的 `slack_url` 和 `slack_username`：
   - 若 `slack_url` 为空则不发请求
   - 若存在则构造 JSON payload
6. 随后 `ping()` 调用 `request(slackSettings.url, {body, headers})`，即对配置中的 URL 发起服务端 POST。
7. 这里使用的是 [slack.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/slack.js) 中引入的 `@tryghost/request`，不是 `request-external`。
8. 因此该接口的数据流是：
   `POST /ghost/api/admin/slack/test` -> `api.slack.sendTest` -> `events.emit('slack.test')` -> `slackTestPing()` -> `ping()` -> 读取 `slack_url` -> `@tryghost/request(slack_url, ...)`

## 4. 漏洞列表

### 漏洞 1: 测试接口可作为已配置目标 URL 的 SSRF 触发器
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口本身不接受 URL 参数，但会无条件触发对 `slack_url` 的服务端 POST。只要攻击者能够预先污染该配置值，或系统中存在能改写 `slack_url` 的其他后台漏洞，该接口就会变成稳定的 SSRF 执行器。更关键的是，这条外联链路使用的是 `@tryghost/request`，在当前静态代码中未看到 `request-external` 那类私网地址与重定向保护。
- 漏洞触发数据流：
  `POST /ghost/api/admin/slack/test` -> `events.emit('slack.test')` -> `slackTestPing()` -> `ping()` -> `settingsCache.get('slack_url')` -> `@tryghost/request(slack_url, {body, headers})`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/slack/test HTTP/1.1
Host: example.com
Authorization: Ghost <valid-admin-token>
```
前置条件是站点设置中的 `slack_url` 已被设为攻击者指定目标，例如：
```text
http://169.254.169.254/latest/meta-data/
http://127.0.0.1:2368/ghost/api/admin/site/
https://attacker.example/webhook
```
- 漏洞利用脚本或命令行：
```bash
curl -X POST \
  -H 'Authorization: Ghost <valid-admin-token>' \
  https://example.com/ghost/api/admin/slack/test
```
如果已能控制 `slack_url`，可用上面的请求重复触发 Ghost 向目标地址发 POST。
- 影响：
  可被用作内网探测、云元数据探测、对外部系统的伪造回调触发器。
- 利用前提：
  需要后台身份，且 `slack_url` 已可控，或后台已被其他漏洞接管。
- 现有防护：
  仅有后台认证。当前代码路径中未见到外联目标 allowlist 或私网阻断。
- 绕过/失败原因分析：
  如果部署方没有启用 Slack，或 `slack_url` 为空，则不会触发请求。

### 漏洞 2: 该接口会把 Ghost 站点标识作为固定 payload 外发到目标 URL
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  触发测试时，Ghost 会向 `slack_url` 发送一条带有站点标题、图标和固定测试文本的 JSON 消息。这会把站点存在性、品牌标识以及“该后台管理员刚执行了测试”这一行为信号外发给目标地址。若 `slack_url` 指向非预期服务，相当于一个可反复触发的出站行为确认器。
- 漏洞触发数据流：
  `POST /ghost/api/admin/slack/test` -> `ping({message: ...})` -> `settingsCache.get('title')` / `blogIcon.getIconUrl()` -> `request(slack_url, body=json)`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/slack/test HTTP/1.1
Host: example.com
Authorization: Ghost <valid-admin-token>
```
- 漏洞利用脚本或命令行：
```bash
while true; do
  curl -s -X POST \
    -H 'Authorization: Ghost <valid-admin-token>' \
    https://example.com/ghost/api/admin/slack/test >/dev/null
  sleep 5
done
```
- 影响：
  可被用于持续确认后台可用性、管理员操作频率以及 Ghost 站点身份信息。
- 利用前提：
  同样依赖 `slack_url` 已配置。
- 现有防护：
  无专门的速率限制或目标校验逻辑。
- 绕过/失败原因分析：
  风险主要是信息外发与可重复触发，不是直接入侵。

## 5. 待验证点
- 需要检查 `slack_url` 的设置入口是否存在独立的 URL 协议/主机白名单约束。
- 需要验证 `@tryghost/request` 是否在 Ghost 的全局封装中额外实现了私网限制；当前从本接口代码路径中没有看到。
- 需要验证此接口是否会被后台 UI 自动触发，从而在 XSS 条件下变成低交互 SSRF gadget。

## 6. 结论
这是一个“无输入但有外发”的后台触发器。风险不在请求体，而在于它会把预配置的 `slack_url` 作为服务端外联目标执行 POST，且当前代码路径未展示 SSRF 级别的目标约束。一旦配置被污染，这个接口就能稳定执行出站请求。
