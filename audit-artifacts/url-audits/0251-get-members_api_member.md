# 接口审计报告

## 1. 审计入口
- 审计函数：`middleware.getMemberData`
- 路由/URL：`GET /members/api/member`
- 文件位置：
  - [ghost/core/core/server/web/members/app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):53
  - [ghost/core/core/server/services/members/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/middleware.js):214
- 认证要求：成员 session

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 成员 session | cookie | request cookies | cookie | 是 | 决定读取哪个 member |
| 请求头 | Cookie/Origin | HTTP headers | string | 是 | 影响 session 恢复 |

## 3. 数据流分析

1. 路由调用 `membersService.ssr.getMemberDataFromSession(req, res)`。
2. 若存在 member session，使用 `formattedMemberResponse(member)` 组织输出。
3. 返回内容包含：
   - `uuid`, `email`, `name`, `firstname`, `expertise`, `avatar_image`
   - `unsubscribe_url`, `subscribed`, `subscriptions`, `paid`, `created_at`
   - `enable_comment_notifications`, `can_comment`, `commenting`
   - 可能包含 `newsletters`, `email_suppression`
4. 若无 session，则返回 `null`；异常时返回 `204`。

## 4. 漏洞列表

### 漏洞 1: 接口回传完整 member profile 与订阅信息，属于高价值账户画像读取面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口会把 email、unsubscribe_url、订阅数组、付费状态、评论能力等完整返回给前端。任何获得成员 session 的 XSS、恶意扩展或同源脚本都可以把这些账户数据一次性导出。
- 漏洞触发数据流：
  成员 session cookie -> `getMemberDataFromSession()` -> `formattedMemberResponse()` -> JSON 响应。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/member HTTP/1.1
  Cookie: ghost-members-ssr=...
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/members/api/member' \
    -H 'Cookie: ghost-members-ssr=SESSION_COOKIE'
  ```
- 影响：
  一旦 session 被窃取，可快速拿到可用于社工和账号接管辅助的完整画像数据。
- 利用前提：
  需要有效成员 session。
- 现有防护：
  不支持匿名读取。
- 绕过/失败原因分析：
  风险主要来自返回面过宽，而非鉴权缺失。

### 漏洞 2: 返回 `unsubscribe_url`，会把邮件控制型链接暴露到前端运行时
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `unsubscribe_url` 属于持有即授权的链接型能力。将它放入普通成员 API 响应会扩大暴露面，前端脚本、浏览器日志、埋点 SDK 或 XSS 都可能收集该 URL。
- 漏洞触发数据流：
  member model -> `formattedMemberResponse()` -> `unsubscribe_url` -> 浏览器/前端 JS。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/member
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/members/api/member' \
    -H 'Cookie: ghost-members-ssr=SESSION_COOKIE' | jq '.unsubscribe_url'
  ```
- 影响：
  放大退订控制链接泄露风险，并可能串联到 newsletter/suppression 操作链。

### 漏洞 3: 无 session 时返回 `null`，有 session 时返回对象，可作为成员登录状态探针
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  该接口对“是否已登录 members session”给出明显的响应差异，适合同源脚本探测当前浏览器成员状态。
- 漏洞触发数据流：
  session presence -> `getMemberDataFromSession()` -> `null/object` 差异。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/member
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i 'https://target/members/api/member'
  ```
- 影响：
  可作为前端状态枚举点，被同源恶意脚本用于识别已登录用户。

## 5. 待验证点
- 需要进一步核对 `formattedMemberResponse()` 是否在不同 feature flag 下返回更多字段。
- 需要评估前端是否会把 `unsubscribe_url` 再次写入 DOM 或日志。

## 6. 结论
该接口的主要问题是返回面较宽。它不是直接越权点，但对任何已拿到成员 session 的攻击者来说，是一站式账户画像与退订控制信息读取接口。
