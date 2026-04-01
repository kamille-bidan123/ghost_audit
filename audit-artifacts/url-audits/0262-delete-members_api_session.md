# 接口审计报告

## 1. 审计入口
- 审计函数：`middleware.deleteSession`
- 路由/URL：`DELETE /members/api/session`
- 文件位置：
  - [ghost/core/core/server/web/members/app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):69
  - [ghost/core/core/server/services/members/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/middleware.js):198
  - [ghost/core/core/server/services/members/members-ssr.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-ssr.js):281
- 认证要求：成员 session

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求体 | `all` | JSON body | bool | 是 | 可选，是否注销所有会话 |
| 成员 session | cookie | request cookies | cookie | 是 | 决定注销对象 |

## 3. 数据流分析

1. 路由使用 `bodyParser.json({limit:'5mb'})`。
2. `deleteSession()` 调用 `membersService.ssr.deleteSession(req, res)`。
3. 在 SSR 层中：
   - 默认删除当前 session cookie
   - 若 `req.body.all === true`，会先加载当前 member，并轮换 `transient_id`，使该成员全部 session 失效
4. 成功返回 `204`，失败返回错误文本。

## 4. 漏洞列表

### 漏洞 1: `all=true` 可一键踢出该成员所有会话，是高影响会话控制写面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口不仅能删除当前 session，还能通过轮换 `transient_id` 让同一成员的所有 session 同时失效。一旦 session 被劫持，攻击者可先发起全局注销制造拒绝服务。
- 漏洞触发数据流：
  session cookie + `{"all":true}` -> `members-ssr.deleteSession()` -> rotate transient_id -> invalidate all sessions。
- 漏洞触发 URL 参数构造：
  ```http
  DELETE /members/api/session HTTP/1.1
  Content-Type: application/json

  {"all":true}
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i -X DELETE 'https://target/members/api/session' \
    -H 'Content-Type: application/json' \
    -H 'Cookie: ghost-members-ssr=SESSION_COOKIE' \
    --data '{"all":true}'
  ```
- 影响：
  直接导致成员在所有设备退出登录，属于用户级 DoS 面。

### 漏洞 2: 5MB body 对仅需布尔值的接口仍偏大，存在轻度应用层 DoS 面
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  该接口业务只需一个 `all` 布尔值，却允许 5MB JSON body。对高频注销请求来说仍有可被滥用的解析成本。
- 漏洞触发数据流：
  大 body -> `bodyParser.json({limit:'5mb'})` -> `deleteSession()`。
- 漏洞触发 URL 参数构造：
  ```http
  DELETE /members/api/session
  {"all":true,"padding":"AAAA...."}
  ```
- 漏洞利用脚本或命令行：
  ```bash
  perl -e 'print "{\"all\":true,\"padding\":\"" . ("A"x3000000) . "\"}"' | \
  curl -s -X DELETE 'https://target/members/api/session' \
    -H 'Content-Type: application/json' \
    -H 'Cookie: ghost-members-ssr=SESSION_COOKIE' \
    --data-binary @-
  ```

### 漏洞 3: 高价值会话操作缺少额外确认，容易被被盗 session 直接滥用
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `all=true` 对用户影响明显，但接口没有额外完整性 token 或再认证步骤。被盗 session 即可直接执行。
- 漏洞触发数据流：
  session -> `deleteSession(req,res)` -> 全局 session 失效。
- 漏洞触发 URL 参数构造：
  ```http
  DELETE /members/api/session
  {"all":true}
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X DELETE 'https://target/members/api/session' \
    -H 'Content-Type: application/json' \
    -H 'Cookie: ghost-members-ssr=SESSION_COOKIE' \
    --data '{"all":true}'
  ```

## 5. 待验证点
- 需要检查成员 session cookie 的 SameSite/Origin 约束是否足以降低浏览器侧 CSRF 触发面。
- 需要确认是否存在成员级会话审计日志。

## 6. 结论
`DELETE /members/api/session` 是一个高影响但简单的会话管理接口。`all=true` 带来的全设备登出能力使其值得按敏感写面处理。
