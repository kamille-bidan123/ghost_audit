# 接口审计报告

## 1. 审计入口
- 审计函数：`api.site.read`
- 路由/URL：`GET /ghost/api/admin/site`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):21
  - [ghost/core/core/server/api/endpoints/site.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/site.js):4
- 认证要求：`mw.publicAdminApi`（公开）

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 无 | 无 | - | - | - | 接口为公开读取，不需要认证 |

## 3. 数据流分析

1. 路由使用 `mw.publicAdminApi`，不会要求登录态；若请求不带 `api_key`，`tokenPermissionCheck` 会直接放行。
2. 控制器 [ghost/core/core/server/api/endpoints/site.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/site.js):4 直接返回 `publicConfig.site`。
3. `publicConfig.site` 实现在 [ghost/core/core/server/services/public-config/site.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/public-config/site.js)：
   - `title`
   - `description`
   - `logo`
   - `icon`
   - `cover_image`
   - `accent_color`
   - `locale`
   - `url`
   - `version`
   - `allow_external_signup`
   - `site_uuid`
   - 可选 `sentry_dsn`
   - 可选 `sentry_env`

## 4. 漏洞列表

### 漏洞 1: 公开接口直接暴露 `site_uuid` 与版本信息，存在稳定站点指纹泄露
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `/site` 是公开接口，任何人都可以读取 `site_uuid` 和 `version`。`site_uuid` 是稳定站点标识，`version` 则可用于版本指纹识别和漏洞匹配。
- 漏洞触发数据流：
  匿名 `GET /ghost/api/admin/site` -> `publicConfig.site` -> 返回 `site_uuid` 与 `version`。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/site HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/site'
  ```
- 影响：
  提供稳定资产标识和版本指纹，便于资产关联和漏洞情报匹配。
- 利用前提：
  无需认证。
- 现有防护：
  无。
- 绕过/失败原因分析：
  这是公开设计导致的直接暴露。

### 漏洞 2: 若启用 client sentry，会公开暴露 `sentry_dsn` 与 `sentry_env`
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  当 `client_sentry` 启用且未禁用时，`site` 响应会直接带出 `sentry_dsn` 和 `sentry_env`。虽然 Sentry DSN 不一定是绝对机密，但公开暴露会帮助攻击者识别监控环境，并可能被滥用发送噪音事件。
- 漏洞触发数据流：
  `GET /site` -> `public-config/site.js` 检查 `client_sentry` -> 将 `dsn/env` 放入响应。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/site HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/site' | jq .
  ```
- 影响：
  暴露前端监控后端点和环境标识，可能被用于噪音注入和环境探测。
- 利用前提：
  站点启用了 client sentry。
- 现有防护：
  配置未启用时不会返回。
- 绕过/失败原因分析：
  暴露与否取决于部署配置。

### 漏洞 3: 公开返回 `allow_external_signup`，泄露注册策略与门户开放状态
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  接口会公开返回站点是否允许外部注册。这为攻击者判断“是否可直接注册成为成员”提供了现成信号。
- 漏洞触发数据流：
  `GET /site` -> `public-config/site.js` 组合 `allow_self_signup`/terms 设置 -> 返回 `allow_external_signup`。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/site HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/site' | jq '.allow_external_signup'
  ```
- 影响：
  便于攻击者选择成员注册或邀请码等后续攻击路径。
- 利用前提：
  无需认证。
- 现有防护：
  无。
- 绕过/失败原因分析：
  属于公开配置泄露。

## 5. 待验证点
- 需要确认 `version` 的 `safe` 形式包含的具体粒度。
- 需要确认是否在默认部署中普遍返回 `site_uuid` 和 sentry 信息。

## 6. 结论
`GET /ghost/api/admin/site` 是公开接口，不存在认证门槛。它暴露的并不是用户数据，而是稳定站点指纹、版本和部署辅助信息，因此对资产枚举和漏洞匹配非常有用。
