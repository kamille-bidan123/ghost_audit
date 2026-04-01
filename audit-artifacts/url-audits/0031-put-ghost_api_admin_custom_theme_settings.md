# 接口审计报告

## 1. 审计入口
- 审计函数：`api.customThemeSettings.edit`
- 路由/URL：`PUT /ghost/api/admin/custom_theme_settings`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):374
  - [ghost/core/core/server/api/endpoints/custom-theme-settings.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/custom-theme-settings.js):16
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求体 | `custom_theme_settings[]` | JSON body | 数组对象 | 是 | 每项至少包含 `key` 和 `value` |
| 请求体字段 | `key` | `frame.data.custom_theme_settings[*].key` | string | 是 | 指定主题设置键 |
| 请求体字段 | `value` | `frame.data.custom_theme_settings[*].value` | mixed | 是 | 最终写入设置值 |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | 影响访问权限 |
| 请求头 | Origin / Host / CORS 相关 | middleware | HTTP headers | 是 | 参与鉴权、重定向、CORS |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):374 定义，调用链为 `mw.authAdminApi -> http(api.customThemeSettings.edit)`。
2. 认证授权链与 GET 版本一致，见 [ghost/core/core/server/web/api/endpoints/admin/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):98。integration token 因 `custom_theme_settings` 不在 allowlist 中而被拒绝；session 用户和 staff token 允许继续。
3. 控制器 [ghost/core/core/server/api/endpoints/custom-theme-settings.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/custom-theme-settings.js):16 在 `edit.query(frame)` 中直接把 `frame.data.custom_theme_settings` 传入 `customThemeSettingsService.api.updateSettings(...)`。
4. `updateSettings(settings)` 位于 [ghost/core/core/shared/custom-theme-settings-cache/custom-theme-settings-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/shared/custom-theme-settings-cache/custom-theme-settings-service.js):92，先做存在性检查：若 `key` 不在 `_activeThemeSettings` 中，抛 `ValidationError`。
5. 随后按 setting 类型做有限校验：
   - `select`：值必须在 `options` 里
   - `boolean`：值必须为 `true/false`
   - `color`：值必须匹配 `^#[0-9a-f]{6}$`
   - 其他类型：无额外格式校验
6. 每个 setting 会通过 `_repository.read({theme, key})` 读取记录，再 `settingRecord.set('value', value)` 并保存。
7. `_repository` 是 [ghost/core/core/shared/custom-theme-settings-cache/custom-theme-settings-bread-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/shared/custom-theme-settings-cache/custom-theme-settings-bread-service.js):1 的简单 BREAD 包装，底层最终走 `models.CustomThemeSetting`。
8. `CustomThemeSetting` 模型在 [ghost/core/core/server/models/custom-theme-setting.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/custom-theme-setting.js):5，对 `boolean` 做 parse/format 转换，对 `image` 类型调用 `urlUtils.toTransformReady()` 和 `transformReadyToAbsolute()`，但没有对 `image` 值本身做 allowlist 或 scheme 校验。
9. 更新后服务会刷新缓存并返回完整 setting 对象列表，输出序列化在 [ghost/core/core/server/api/endpoints/utils/serializers/output/custom-theme-settings.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/custom-theme-settings.js):8。

## 4. 漏洞列表

### 漏洞 1: 非 `select/boolean/color` 类型缺乏服务端格式校验，可能形成主题侧存储型 XSS 或危险 URL 注入
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  `updateSettings()` 只对少数类型做严格校验，其他类型默认放行。特别是 `image` 类型仅在模型层做 URL 规格转换，没有看到 scheme、域名、协议或危险内容过滤。若主题模板在前台或后台将这些 setting 值以未安全编码的方式插入 HTML、CSS、JS、URL 属性，攻击者可通过该接口持久化恶意值，并在后续主题渲染时触发 XSS 或危险资源加载。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/custom_theme_settings` -> `frame.data.custom_theme_settings[*].value` -> `CustomThemeSettingsService.updateSettings()` -> `_repository.read()` -> `settingRecord.set('value', value)` -> `models.CustomThemeSetting.save()` -> `_valueCache.populate()` -> 主题/后台后续读取该值并渲染。
- 漏洞触发 URL 参数构造：
  ```http
  PUT /ghost/api/admin/custom_theme_settings HTTP/1.1
  Host: target
  Content-Type: application/json

  {
    "custom_theme_settings": [
      {
        "key": "hero_image",
        "value": "javascript:alert(1)"
      }
    ]
  }
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i -X PUT 'https://target/ghost/api/admin/custom_theme_settings' \
    -H 'Content-Type: application/json' \
    -H 'Cookie: ghost-admin-api-session=REDACTED' \
    --data '{
      "custom_theme_settings": [
        {"key": "hero_image", "value": "javascript:alert(1)"}
      ]
    }'
  ```
  另一个更贴近 HTML 注入的 PoC：
  ```bash
  curl -i -X PUT 'https://target/ghost/api/admin/custom_theme_settings' \
    -H 'Content-Type: application/json' \
    -H 'Cookie: ghost-admin-api-session=REDACTED' \
    --data '{
      "custom_theme_settings": [
        {"key": "headline_text", "value": "\" autofocus onfocus=alert(1) x=\""}
      ]
    }'
  ```
- 影响：
  取决于主题如何消费这些设置值，可能导致前台存储型 XSS、恶意外链注入、样式破坏或钓鱼内容持久化。
- 利用前提：
  需要后台权限，且目标主题存在把相应 setting 值不安全渲染到页面的使用方式。
- 现有防护：
  键名必须存在于活动主题定义中；`select/boolean/color` 有显式校验；integration token 无法调用该接口。
- 绕过/失败原因分析：
  若主题模板对值做了正确 HTML/URL/CSS 上下文编码，此问题不会落地成可利用漏洞。因此当前只能判为“可能存在”，需要结合具体主题模板验证。

### 漏洞 2: Staff token 可修改自定义主题设置，可能扩大自动化滥用面
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  `tokenPermissionCheck` 只对少数 staff token 路由做阻断，`custom_theme_settings` 不在 blocklist 中。因此如果某个 staff token 泄露，它似乎可以直接修改主题设置。是否符合产品权限设计需要进一步确认。
- 漏洞触发数据流：
  `Authorization: Ghost <staff token>` -> `mw.authAdminApi` -> `tokenPermissionCheck` staff token 分支放行 -> `api.customThemeSettings.edit`。
- 漏洞触发 URL 参数构造：
  ```http
  PUT /ghost/api/admin/custom_theme_settings HTTP/1.1
  Host: target
  Authorization: Ghost <staff-token-jwt>
  Content-Type: application/json
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i -X PUT 'https://target/ghost/api/admin/custom_theme_settings' \
    -H 'Authorization: Ghost STAFF_TOKEN' \
    -H 'Content-Type: application/json' \
    --data '{"custom_theme_settings":[{"key":"headline_text","value":"changed"}]}'
  ```
- 影响：
  若 staff token 分发范围较大，可能提升对主题展示内容的自动化篡改风险。
- 利用前提：
  需要有效 staff token。
- 现有防护：
  integration token 被拦截；只有后台主体或带 user_id 的 token 可以通过。
- 绕过/失败原因分析：
  这更像权限设计审查点，而非明确漏洞；若产品设计本就允许 staff token 改主题设置，则不成立。

## 5. 待验证点
- 需要定位当前活动主题模板中这些 setting 的实际使用位置，验证是否存在未编码插入 HTML/属性/URL/CSS 的场景。
- 需要验证 `image` 类型是否在前端被用于 `<img src>`, `style="background-image:url(...)"` 或 `<a href>` 等高风险上下文。
- 需要确认 staff token 修改自定义主题设置是否为预期能力。

## 6. 结论
该接口本身没有明显的 SQL 注入、路径穿越或直接越权，但它是一个典型的“配置写入口”。真正风险在于服务端对部分 setting 类型缺乏强约束，导致危险值可以被持久化到主题设置系统中。如果主题模板存在不安全渲染，这个接口可成为存储型 XSS 的写入入口。因此它应被视为高价值配置面，后续必须结合具体主题模板继续验证。
