# 接口审计报告

## 1. 审计入口
- 审计函数：`api.settings.verifyKeyUpdate`
- 路由/URL：`PUT /ghost/api/admin/settings/verifications`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:89`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| JSON Body | `token` | `frame.data.token` | Magic-link token 字符串 | 是 | 用于确认设置项邮箱变更 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | Admin API token |
| Cookie | `ghost-admin-api-session` | Header | Session Cookie | 是 | 后台 session |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):89 注册为 `PUT /ghost/api/admin/settings/verifications/`，中间件为 `mw.authAdminApi`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/settings.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/settings.js):61 的 `verifyKeyUpdate`：
   - `permissions: {method: 'edit'}`
   - 读取 `frame.data.token`
   - 调用 `settingsBREADService.verifyKeyUpdate(frame.data.token)`
   - 然后重新 `browse()` 全量设置并返回
3. `verifyKeyUpdate(token)` 位于 [ghost/core/core/server/services/settings/settings-bread-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/settings/settings-bread-service.js):240：
   - `magicLinkService.getDataFromToken(token)` 解析 token
   - 从 token 中读取 `{key, value}`
   - 校验 `key` 必须属于 `EMAIL_KEYS`
   - `EMAIL_KEYS` 当前定义为 `['members_support_address']`
   - 调用 `SettingsModel.edit({key, value})` 持久化
4. 生成验证邮件的入口位于同文件 [ghost/core/core/server/services/settings/settings-bread-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/settings/settings-bread-service.js):371：
   - `sendEmailVerificationMagicLink({email, key})`
   - `magicLinkService.sendMagicLink({email, tokenData: {key, value: email}})`
5. 因此真正的写入目标不来自普通请求字段，而是来自 token 内部的 `{key, value}`。当前静态代码中，`key` 已被显式白名单限制为 `members_support_address`。

## 4. 漏洞列表

### 漏洞 1: 确认 token 的一次性消费与重放边界在本函数中不可见
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  本接口本身只做“解 token -> 校验 key -> 写库”，未在函数内看到一次性消费、版本号绑定、或“仅允许最新待确认值生效”的显式逻辑。如果验证 token 在有效期内可重复使用，那么任何获取该 token 的已认证后台调用方，都能重复触发设置确认。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/settings/verifications`
  -> `api.settings.verifyKeyUpdate`
  -> `settingsBREADService.verifyKeyUpdate(token)`
  -> `magicLinkService.getDataFromToken(token)`
  -> `SettingsModel.edit({key, value})`
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/settings/verifications HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
Content-Type: application/json

{
  "token": "SETTINGS_VERIFICATION_TOKEN"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/settings/verifications' \
  -X PUT \
  -H 'Authorization: Ghost REDACTED' \
  -H 'Content-Type: application/json' \
  --data '{"token":"SETTINGS_VERIFICATION_TOKEN"}'
```
- 影响：
  若 token 可重放，则邮箱确认动作会退化为“持有 token 即可重复执行”的 bearer 操作。
- 利用前提：
  需要获取有效 token，并具备后台认证能力。
- 现有防护：
  `mw.authAdminApi` 鉴权、`permissions.edit`、`EMAIL_KEYS` 白名单。
- 绕过/失败原因分析：
  由于这里只允许确认 `members_support_address`，即使可重放，影响面也明显小于任意字段更新。

## 5. 待验证点
- `magicLinkService.getDataFromToken(token)` 底层 token provider 是否一次性消费、是否存在过期控制、是否可重放。
- 当后台先后发起多次 `members_support_address` 更新请求时，旧 token 是否仍能覆盖新值。
- integration token 是否允许触发该接口的 `settings.edit` 权限。

## 6. 结论
该接口当前未见明确高危漏洞。它已经对可更新 key 做了显式白名单限制，安全性明显优于 newsletter 同类确认接口。需要继续确认的主要是 token 的一次性与重放边界。
