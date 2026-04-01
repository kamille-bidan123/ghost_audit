# 接口审计报告

## 1. 审计入口
- 审计函数：`middleware.getMemberNewsletters`
- 路由/URL：`GET /members/api/member/newsletters`
- 文件位置：
  - [ghost/core/core/server/web/members/app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):39
  - [ghost/core/core/server/services/members/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/middleware.js):250
- 认证要求：`authMemberByUuid`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `uuid` | query string | string | 是 | 可选，若无则尝试 session |
| 查询参数 | `key` | query string | hmac string | 是 | 与 uuid 配套 |
| 成员 session | cookies | cookie | 是 | 也可认证 |

## 3. 数据流分析

1. 路由直接走 `authMemberByUuid`，不需要先 `loadMemberSession`。
2. `authMemberByUuid` 支持：
   - session 已认证
   - `uuid` + HMAC `key`
3. `getMemberNewsletters` 返回：
   - `uuid`, `email`, `name`, `newsletters`, `enable_comment_notifications`, `status`
   - 并格式化 newsletters 为 `id/uuid/name/description/sort_order`

## 4. 漏洞列表

### 漏洞 1: `uuid + key` 持有式认证可直接读取成员邮箱与 newsletter 偏好
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  只要持有 `uuid` 和 HMAC `key`，无需 session 即可读取该成员邮箱和 newsletter 订阅偏好。该链接模型适合从日志、邮件链接或浏览器历史中被复用。
- 漏洞触发数据流：
  `GET /member/newsletters?uuid=...&key=...` -> `authMemberByUuid` -> `getMemberNewsletters()` -> 返回邮箱和偏好。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/member/newsletters?uuid=UUID&key=HMAC HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/members/api/member/newsletters?uuid=UUID&key=HMAC'
  ```
- 影响：
  泄露成员邮箱地址和 newsletter 选择。

### 漏洞 2: 返回完整 newsletter 名称和描述，放大成员兴趣画像暴露
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  响应不仅告诉你订阅了哪些 newsletter，还会返回 `name/description/sort_order`，有助于构建兴趣画像。
- 漏洞触发数据流：
  member -> `formatNewsletterResponse()` -> `name/description` 暴露。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/member/newsletters?uuid=UUID&key=HMAC
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/members/api/member/newsletters?uuid=UUID&key=HMAC' | jq .
  ```

### 漏洞 3: 可作为查询参数式成员身份探针，便于验证 `uuid+key` 是否有效
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  成功与失败响应差异可被用来验证一对 `uuid+key` 是否有效。
- 漏洞触发数据流：
  `uuid/key` -> `authMemberByUuid` -> 401/200 响应差异。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/member/newsletters?uuid=UUID&key=GUESS
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i 'https://target/members/api/member/newsletters?uuid=UUID&key=GUESS'
  ```

## 5. 待验证点
- 需要确认 `key` 是否会在 unsubscribe 邮件等真实链路中广泛出现。

## 6. 结论
该接口的关键问题是持有式 `uuid+key` 认证，使 newsletter 偏好读取在 session 外也可完成。
