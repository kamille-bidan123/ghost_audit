# 接口审计报告

## 1. 审计入口
- 审计函数：`api.authentication.isInvitation`
- 路由/URL：`GET /ghost/api/admin/authentication/invitation`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:289`
- 认证要求：公开接口，无后台认证

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `email` | Query | Email 字符串 | 是 | validator 会校验邮箱格式 |
| URL | Path | HTTP Path | 固定路径 | 否 | 无路径参数 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):289 注册为 `GET /ghost/api/admin/authentication/invitation`，直接映射到 `http(api.authentication.isInvitation)`。
2. 该接口未使用 `mw.authAdminApi`，因此是公开 admin API endpoint。
3. 输入校验在 [ghost/core/core/server/api/endpoints/utils/validators/input/invitations.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/validators/input/invitations.js):37 的 `isInvitation()` 完成，只检查：
   - `email` 必须为字符串
   - `email` 必须满足 `validator.isEmail`
4. 业务逻辑在 [ghost/core/core/server/api/endpoints/authentication.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/authentication.js):188 的 `isInvitation`：
   - 调用 `auth.setup.assertSetupCompleted(true)()`
   - 读取 `frame.data.email`
   - 查询 `models.Invite.findOne({email, status: 'sent'}, frame.options)`
5. 敏感操作点：
   - 公开查询邀请状态
   - 以外部可控 `email` 作为数据库查询条件
6. 从当前代码看，没有明显 SQL 注入路径；查询通过 ORM 条件对象构造，且邮箱格式已校验。

## 4. 漏洞列表

### 漏洞 1: 邀请状态枚举
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  该接口公开接受任意邮箱并查询是否存在 `status='sent'` 的邀请记录。攻击者可批量枚举邮箱，判断某邮箱是否处于“已发邀请未使用”状态，从而推断团队成员招募、组织人员名单或针对性社工机会。
- 漏洞触发数据流：
  `GET /ghost/api/admin/authentication/invitation?email=...`
  -> `validators/input/invitations.isInvitation`
  -> `api.authentication.isInvitation`
  -> `models.Invite.findOne({email, status:'sent'})`
  -> 返回是否命中邀请记录
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/authentication/invitation?email=victim@example.com HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/authentication/invitation?email=victim@example.com'
```
批量枚举示例：
```bash
while read email; do
  code=$(curl -s -o /tmp/out.json -w '%{http_code}' \
    "https://target/ghost/api/admin/authentication/invitation?email=${email}")
  printf '%s\t%s\n' "$email" "$code"
done < emails.txt
```
- 影响：
  泄露受邀邮箱是否存在，辅助组织画像、鱼叉邮件、社工攻击。
- 利用前提：
  无需认证。
- 现有防护：
  仅有邮箱格式校验；未见速率限制或统一响应模糊化。
- 绕过/失败原因分析：
  攻击不依赖绕过；只要能访问公开接口即可批量测试。

## 5. 待验证点
- 实际响应体在“命中邀请”和“未命中邀请”时是否可被稳定区分。
- 上游是否存在未展示的全局速率限制或 WAF。

## 6. 结论
该接口没有明显注入风险，但存在公开的邀请状态枚举问题。若该接口并非产品必须公开，建议最少做响应模糊化和速率限制。
