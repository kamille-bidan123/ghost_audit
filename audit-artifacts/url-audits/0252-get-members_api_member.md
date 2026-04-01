# 接口审计报告

## 1. 审计入口
- 审计函数：`middleware.loadMemberSession + middleware.accessInfoSession + middleware.getMemberData`
- 路由/URL：`GET /members/api/member`
- 文件位置：
  - [ghost/core/core/server/web/members/app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):51
  - [ghost/core/core/server/services/members/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/middleware.js):77
  - [ghost/core/core/server/services/members/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/middleware.js):214
- 认证要求：成员 session；本报告聚焦 `cacheMembersContent:enabled` 分支

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 成员 session | cookie | request cookies | cookie | 是 | 恢复 member |
| 响应头副作用 | `Set-Cookie` | response headers | cookie | 否 | 写入 `ghost-access` 和 `ghost-access-hmac` |
| 订阅状态 | member subscriptions | model | relation | 否 | 决定 tier/timestamp |

## 3. 数据流分析

1. 当 `cacheMembersContent:enabled` 时，请求先经过 `loadMemberSession` 恢复 `req.member`。
2. `accessInfoSession` 在响应出站前调用 `setAccessCookies()`。
3. `setAccessCookies()` 把当前 member 的 tier 与当前时间戳拼成 `ghost-access=<tier>:<timestamp>`，再计算 `ghost-access-hmac`。
4. 最终 `getMemberData()` 仍返回完整 member profile。
5. 这两个 access cookies 用于前台缓存/访问控制加速，生命周期为 3600 秒。

## 4. 漏洞列表

### 漏洞 1: 开启缓存实验特性后，接口会额外暴露 tier 级别访问 cookie，扩大成员分层信息泄露面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该分支除返回 member profile 外，还会设置 `ghost-access` 和 `ghost-access-hmac`。其中 `ghost-access` 明文包含 tier id 和时间戳，任何可读响应头的前端或代理日志都可获取用户分层信息。
- 漏洞触发数据流：
  member session -> `loadMemberSession()` -> `accessInfoSession()` -> `setAccessCookies(memberTier:timestamp)` -> `Set-Cookie`。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/member HTTP/1.1
  Cookie: ghost-members-ssr=...
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i 'https://target/members/api/member' \
    -H 'Cookie: ghost-members-ssr=SESSION_COOKIE'
  ```
- 影响：
  泄露用户所在 tier 和最近访问时间粒度，放大成员分层情报暴露。
- 利用前提：
  目标部署启用了 `cacheMembersContent`。
- 现有防护：
  cookie 为 `HttpOnly; SameSite=Strict`。
- 绕过/失败原因分析：
  即使 JS 不可读，代理、边缘日志、调试工具和服务器侧转储仍可看到明文 tier。

### 漏洞 2: `ghost-access` 采用“明文 tier + HMAC”模式，若前台缓存链误配，可能造成授权/缓存判断混淆
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该机制把成员分层信息编码进 cookie 供缓存层使用。如果反向代理、CDN 或主题逻辑只使用 `ghost-access` 而忽略配套 HMAC，可能被手工伪造导致缓存越权或内容错配。
- 漏洞触发数据流：
  `ghost-access` cookie -> 缓存/前台访问判断逻辑 -> 会员分层内容路由。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/member
  Cookie: ghost-members-ssr=...; ghost-access=PAID_TIER:9999999999
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i 'https://target/members/api/member' \
    -H 'Cookie: ghost-members-ssr=SESSION_COOKIE; ghost-access=fake-tier:9999999999'
  ```
- 影响：
  在外围系统误用 cookie 的情况下，可能形成缓存投毒或分层内容误判。
- 利用前提：
  需要外层组件错误地只信任明文 cookie。
- 现有防护：
  Ghost 同时生成 HMAC cookie。
- 绕过/失败原因分析：
  这更像部署耦合风险，但成员 API 是该能力的源头。

### 漏洞 3: 接口兼具 profile 返回和缓存 cookie 写入，会提升单点暴露价值
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  同一个读取接口同时返回账户数据并刷新访问层 cookie，使其在被 XSS、代理日志或调试脚本触发时能产出更多安全相关副作用。
- 漏洞触发数据流：
  GET -> profile JSON + `Set-Cookie` side effect。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/member
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i 'https://target/members/api/member' \
    -H 'Cookie: ghost-members-ssr=SESSION_COOKIE'
  ```

## 5. 待验证点
- 需要结合前台缓存组件确认 `ghost-access` 的消费方是否始终校验 HMAC。
- 需要确认这些 access cookies 是否会出现在 CDN 日志或边缘规则中。

## 6. 结论
在启用 members content cache 的部署中，`GET /members/api/member` 不再只是资料读取接口，还承担了访问层 cookie 下发职责。这会把会员分层与缓存控制的安全性部分耦合到一个高频 API 上。
