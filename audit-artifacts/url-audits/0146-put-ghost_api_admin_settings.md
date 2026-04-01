# 接口审计报告

## 1. 审计入口
- 审计函数：`api.settings.edit`
- 路由/URL：`PUT /ghost/api/admin/settings`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:88`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求体 | `settings[]` | `frame.data.settings` | 数组 | 是 | 每项包含 `key`,`value` |
| 请求体字段 | `key` | `settings[*].key` | 字符串 | 是 | 指定设置项 |
| 请求体字段 | `value` | `settings[*].value` | mixed | 是 | 目标设置值 |
| 请求头 | `Authorization` | 管理鉴权链 | `Ghost <jwt>` | 是 | token 或 session |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由定义于 `routes.js:88`：`router.put('/settings', mw.authAdminApi, http(api.settings.edit))`。
2. `mw.authAdminApi` 对 integration token 不放行 `PUT /settings`，因此主要由后台用户/staff token 调用。
3. endpoint 见 `ghost/core/core/server/api/endpoints/settings.js`：
   - 先执行 `getStripeConnectData(frame)`，若 body 中包含 `stripe_connect_integration_token` 则会派生 Stripe Connect 数据
   - 调用 `settingsBREADService.edit(frame.data.settings, frame.options, stripeConnectData)`
   - 编辑完成后再次 `browse(frame.options.context)` 返回全量设置视图
4. 同文件可见设置集合里包含大量高敏 key，例如 Stripe connect key、members webhook secret 等。
5. 接口风险核心在于：这是系统级配置写入口，可改变支付、邮件、members 与安全相关行为。

## 4. 漏洞列表

### 漏洞 1: 系统级配置写入口，高价值持久化控制面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口允许批量修改系统设置。攻击者一旦获得可调用该接口的后台身份，就能持久化改变全站行为，包括安全开关、外部集成、支付与 members 相关参数。这不是传统注入问题，而是高敏管理面本身的风险集中点。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/settings` -> `api.settings.edit` -> `settingsBREADService.edit(settings...)` -> 设置持久化 -> 返回新设置集合
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/settings HTTP/1.1
Host: target
Authorization: Ghost <staff-or-admin-token>
Content-Type: application/json

{
  "settings": [
    {"key":"title","value":"changed"},
    {"key":"description","value":"changed"}
  ]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -s -X PUT \
  -H 'Authorization: Ghost <staff-or-admin-token>' \
  -H 'Content-Type: application/json' \
  -d '{"settings":[{"key":"title","value":"changed"}]}' \
  https://target/ghost/api/admin/settings
```
- 影响：
  可持久化篡改全站行为。
- 利用前提：
  需要后台身份。
- 现有防护：
  后台鉴权与 settings service 内部校验。
- 绕过/失败原因分析：
  不需要绕过；这是管理面高敏能力。

### 漏洞 2: 返回全量设置视图，需确认是否会把敏感设置回显给调用方
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  `edit()` 在成功后会调用 `settingsBREADService.browse(frame.options.context)` 返回设置集合。若该返回集未严格过滤敏感 key，则调用者可能在一次写请求中同时获取不应暴露的配置。
- 漏洞触发数据流：
  `PUT /settings` -> `settingsBREADService.edit(...)` -> `settingsBREADService.browse(context)` -> 响应
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/settings HTTP/1.1
Content-Type: application/json

{"settings":[{"key":"title","value":"probe"}]}
```
- 漏洞利用脚本或命令行：
```bash
curl -s -X PUT \
  -H 'Authorization: Ghost <token>' \
  -H 'Content-Type: application/json' \
  -d '{"settings":[{"key":"title","value":"probe"}]}' \
  https://target/ghost/api/admin/settings
```
- 影响：
  可能扩大配置读取面。
- 利用前提：
  需要有效后台身份。
- 现有防护：
  依赖 `browse()` 的上下文过滤。
- 绕过/失败原因分析：
  需运行态确认响应字段。

## 5. 待验证点
- staff token 是否能调用该接口。
- 返回体是否包含 Stripe、members、session 或 webhook secret 类字段。

## 6. 结论
这是系统级高敏配置写入口，最需要验证的是返回值裁剪和角色边界，而不是输入污染。
