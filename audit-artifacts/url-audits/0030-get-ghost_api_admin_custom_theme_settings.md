# 接口审计报告

## 1. 审计入口
- 审计函数：`api.customThemeSettings.browse`
- 路由/URL：`GET /ghost/api/admin/custom_theme_settings`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):373
  - [ghost/core/core/server/api/endpoints/custom-theme-settings.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/custom-theme-settings.js):7
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| URL 路径 | 无 | 路由本身 | 固定路径 | 否 | 无路径参数 |
| 查询参数 | 任意 query | Express `req.query` | query string | 是 | 本接口自身未消费业务 query |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | 影响是否能访问接口 |
| 请求头 | Origin / Host / CORS 相关 | `mw.authAdminApi` | HTTP headers | 是 | 仅参与鉴权/跨域/跳转逻辑 |

## 3. 数据流分析

1. 路由从 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):373 进入，调用链为 `mw.authAdminApi -> http(api.customThemeSettings.browse)`。
2. `mw.authAdminApi` 定义在 [ghost/core/core/server/web/api/endpoints/admin/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):98，顺序执行：
   - `auth.authenticate.authenticateAdminApi`
   - `auth.authorize.authorizeAdminApi`
   - `apiMw.updateUserLastSeen`
   - `apiMw.cors`
   - `shared.middleware.urlRedirects.adminSSLAndHostRedirect`
   - `shared.middleware.prettyUrls`
   - `tokenPermissionCheck`
3. `authenticateAdminApi` 在 [ghost/core/core/server/services/auth/authenticate.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/authenticate.js):6 组合了 `apiKeyAuth.admin.authenticate` 与 `session.authenticate`。因此该接口允许后台 session、staff token 或 integration token 进入第一层鉴权。
4. `authorizeAdminApi` 在 [ghost/core/core/server/services/auth/authorize.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/authorize.js):24 检查 `req.user` 或 `req.api_key` 是否存在。
5. `tokenPermissionCheck` 在 [ghost/core/core/server/web/api/endpoints/admin/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):13 对 integration token 做 URL allowlist 检查。`custom_theme_settings` 不在 allowlist 中，因此普通 integration token 不能访问本接口；session 用户和 staff token 可以访问。
6. 进入控制器 [ghost/core/core/server/api/endpoints/custom-theme-settings.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/custom-theme-settings.js):7 后，`browse.query()` 直接调用 `customThemeSettingsService.api.listSettings()`，不消费任何外部业务参数。
7. 服务包装器 [ghost/core/core/server/services/custom-theme-settings.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/custom-theme-settings.js):7 初始化 `CustomThemeSettingsService`，底层依赖当前活动主题的内存缓存。
8. `listSettings()` 在 [ghost/core/core/shared/custom-theme-settings-cache/custom-theme-settings-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/shared/custom-theme-settings-cache/custom-theme-settings-service.js):82 将 `_activeThemeSettings` 转成数组返回。
9. 内部缓存构建逻辑在同文件 :260 附近，会根据主题定义把 setting 的 `id/type/value/options/visibility` 等数据拼装出来；`_computeCachedSettings()` 会根据 `visibility` 表达式决定某些值是否隐藏。
10. 最终输出序列化在 [ghost/core/core/server/api/endpoints/utils/serializers/output/custom-theme-settings.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/custom-theme-settings.js):1，把返回值直接包进 `custom_theme_settings` 字段返回 JSON。

## 4. 漏洞列表

### 漏洞 1: 自定义主题设置元数据与值泄露给已认证后台主体
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  本接口会返回当前活动主题的自定义设置定义和值。若某些主题错误地把敏感信息存进自定义主题设置，或 visibility 规则设计不当，这个接口会把值暴露给拥有后台访问能力的主体。代码中已经有 `visibility` 相关隐藏逻辑，但是否足以覆盖所有敏感主题设置，取决于主题定义本身。
- 漏洞触发数据流：
  `GET /ghost/api/admin/custom_theme_settings` -> `mw.authAdminApi` -> `api.customThemeSettings.browse` -> `CustomThemeSettingsService.listSettings()` -> 输出完整设置对象数组。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/custom_theme_settings HTTP/1.1
  Host: target
  Cookie: ghost-admin-api-session=...
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i 'https://target/ghost/api/admin/custom_theme_settings' \
    -H 'Cookie: ghost-admin-api-session=REDACTED'
  ```
- 影响：
  可能暴露主题级配置值、可选项、可见性规则，帮助攻击者理解主题模板行为；若主题把不该放入该机制的敏感值放进去，存在配置泄露风险。
- 利用前提：
  需要已认证后台访问权限。
- 现有防护：
  `mw.authAdminApi` 限制匿名访问；integration token allowlist 不包含 `custom_theme_settings`；缓存层支持 `visibility` 隐藏值。
- 绕过/失败原因分析：
  当前没有证据表明匿名或低权限 integration token 可以直接访问，因此这不是传统越权；风险取决于主题配置习惯。

## 5. 待验证点
- 需要结合真实主题样本验证：是否有主题把敏感 URL、私有资源路径或第三方凭证误存在 custom theme settings 中。
- 需要验证 staff token 是否按产品设计允许读取该接口；代码上未禁止。
- 需要结合前端使用点确认返回对象中的 `value/options/help/description` 是否会被未转义渲染到管理端页面中。

## 6. 结论
该接口本身数据流较短，没有明显的注入、越权或文件处理风险。主要风险不是“接口实现漏洞”，而是“主题配置值是否被错误地当成安全数据暴露给后台主体”。以当前代码证据看，未发现明确可利用漏洞，但值得在真实主题样本和后台渲染链路中继续验证信息泄露与 XSS 面。
