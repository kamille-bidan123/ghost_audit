# 接口审计报告

## 1. 审计入口
- 审计函数：`api.settings.browse`
- 路由/URL：`GET /ghost/api/admin/settings`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:87`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `group` | `frame.options.group` | 字符串 | 是 | 设置分组 |
| 请求头 | `Authorization` | 管理鉴权链 | `Ghost <jwt>` | 是 | token 或 session |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由定义于 `routes.js:87`：`router.get('/settings', mw.authAdminApi, http(api.settings.browse))`。
2. `mw.authAdminApi` 对 integration token 允许 `settings: ['GET']`。
3. endpoint 见 `ghost/core/core/server/api/endpoints/settings.js`：
   - 仅允许 `options: ['group']`
   - 调用 `settingsBREADService.browse(frame.options.context)`
4. 该接口属于全站设置读取面，输出内容范围取决于 settings service 对当前上下文的过滤。
5. 同文件其它分支可见存在极敏设置，例如：
   - `stripe_connect_secret_key`
   - `members_stripe_webhook_secret`
   - session secret / members secret 等
6. 因此关键风险在于 browse 序列化是否充分裁剪，以及 integration token 是否应具备这类读取能力。

## 4. 漏洞列表

### 漏洞 1: integration token 可读取设置集合，存在高价值配置暴露面
- 结论：待验证
- 漏洞等级：高
- 漏洞原理：
  路由 allowlist 允许 integration token 对 `settings` 执行 `GET`。若 `settingsBREADService.browse()` 对 integration 上下文的过滤不严格，可能返回大量配置，甚至触及支付、邮件、webhook 或安全策略信息。
- 漏洞触发数据流：
  `GET /ghost/api/admin/settings` -> `mw.authAdminApi` -> `tokenPermissionCheck(settings GET 放行)` -> `api.settings.browse` -> `settingsBREADService.browse(...)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/settings HTTP/1.1
Host: target
Authorization: Ghost <integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <integration-token>' \
  https://target/ghost/api/admin/settings
```
- 影响：
  若返回范围过宽，将形成系统级配置情报暴露，甚至可能泄露敏感密钥材料。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  依赖 `settingsBREADService` 的内部过滤逻辑。
- 绕过/失败原因分析：
  风险大小高度依赖运行态输出，需要实际验证返回字段。

## 5. 待验证点
- integration token 调用该接口时返回的具体 settings key 集合。
- 是否会泄露 Stripe、members、session、mail 或 webhook 相关敏感字段。
- `group` 参数是否能扩大可见范围。

## 6. 结论
这是一个潜在高风险配置读取入口，关键不是注入，而是返回数据的敏感度与 integration token 的可见范围。
