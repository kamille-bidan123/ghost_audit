# 接口审计报告

## 1. 审计入口
- 审计函数：`middleware.deleteSuppression`
- 路由/URL：`DELETE /members/api/member/suppression`
- 文件位置：
  - [ghost/core/core/server/web/members/app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):66
  - [ghost/core/core/server/services/members/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/middleware.js):228
- 认证要求：成员 session

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 成员 session | cookie | request cookies | cookie | 是 | 决定操作哪个 member |
| 业务副作用 | suppression list | email suppression service | write | 否 | 从抑制列表删除邮箱 |

## 3. 数据流分析

1. 接口从 session 读取当前 member。
2. 调用 `emailSuppressionList.removeEmail(member.email)` 从全局 suppression list 中删除该邮箱。
3. 再调用 `membersService.api.members.update({email_disabled:false}, {id: member.id})` 重置成员邮件禁用状态。
4. 成功返回 `204`。

## 4. 漏洞列表

### 漏洞 1: 单次请求同时修改 suppression list 与 member 状态，属于高影响邮件恢复写面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口不仅恢复当前 member 的邮件开关，还会从全局 suppression list 删除邮箱。一旦成员 session 被盗，攻击者可以重新开启本应被压制的邮件投递。
- 漏洞触发数据流：
  session -> `getMemberDataFromSession()` -> `removeEmail(member.email)` -> `members.update({email_disabled:false})`。
- 漏洞触发 URL 参数构造：
  ```http
  DELETE /members/api/member/suppression HTTP/1.1
  Cookie: ghost-members-ssr=...
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i -X DELETE 'https://target/members/api/member/suppression' \
    -H 'Cookie: ghost-members-ssr=SESSION_COOKIE'
  ```
- 影响：
  可能导致先前因投诉、退信或运营策略被禁发的邮箱重新进入投递路径。

### 漏洞 2: 缺少额外确认或完整性 token，敏感邮件恢复动作完全依赖 session
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  这是一个敏感写操作，但没有二次确认、integrity token 或邮件确认链。任何已获取成员 session 的攻击者都能静默恢复邮件投递。
- 漏洞触发数据流：
  session cookie -> `deleteSuppression()` -> side effects on suppression + member record。
- 漏洞触发 URL 参数构造：
  ```http
  DELETE /members/api/member/suppression
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X DELETE 'https://target/members/api/member/suppression' \
    -H 'Cookie: ghost-members-ssr=SESSION_COOKIE'
  ```

### 漏洞 3: 返回 `204` 无细粒度审计信息，不利于追踪误操作和攻击重放
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  成功和重复调用都可能表现为简单的 `204`，如果外围审计日志不足，不利于定位谁恢复了 suppression 状态。
- 漏洞触发数据流：
  DELETE -> side effects -> `204 No Content`。
- 漏洞触发 URL 参数构造：
  ```http
  DELETE /members/api/member/suppression
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i -X DELETE 'https://target/members/api/member/suppression' \
    -H 'Cookie: ghost-members-ssr=SESSION_COOKIE'
  ```

## 5. 待验证点
- 需要检查 suppression service 是否会记录删除审计日志。
- 需要确认成员前端是否有明确的恢复邮件提示和确认流程。

## 6. 结论
该接口是一个高影响邮件投递恢复写面。它不复杂，但副作用重，且完全依赖 session，适合被列为 members 侧敏感操作重点保护对象。
