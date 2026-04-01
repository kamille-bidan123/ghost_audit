# 接口审计报告

## 1. 审计入口
- 审计函数：`api.themes.activate`
- 路由/URL：`PUT /ghost/api/admin/themes/:name/activate`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):224
  - [ghost/core/core/server/api/endpoints/themes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/themes.js):31
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `name` | URL path | string | 是 | 目标主题名 |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 允许 `themes PUT` |

## 3. 数据流分析

1. endpoint 校验 `name` 必填，然后：
   - 对 `customThemes` 限制执行 host limit 检查
   - 调用 `themeService.api.activate(themeName)`
   - 将 `active_theme` 设置写入 `models.Settings.edit()`
   - 返回 `themeService.api.getJSON(themeName, themeErrors)`
2. `activate()` 直接切换站点当前主题，影响前台渲染。
3. integration token allowlist 中 `themes: ['POST','PUT']`，因此泄露的 integration token 可调用激活接口。

## 4. 漏洞列表

### 漏洞 1: Integration token 可直接切换活动主题，存在高影响前台篡改风险
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  一旦 integration token 泄露，攻击者无需后台 session 就能调用主题激活接口，把站点切换到攻击者预置的恶意主题或低质量主题，立即影响前台渲染和用户看到的内容。
- 漏洞触发数据流：
  `Authorization: Ghost <integration token>` -> `tokenPermissionCheck` 放行 `themes PUT` -> `themeService.api.activate(themeName)` -> `models.Settings.edit(active_theme)`。
- 漏洞触发 URL 参数构造：
  ```http
  PUT /ghost/api/admin/themes/evil-theme/activate HTTP/1.1
  Host: target
  Authorization: Ghost <integration-token>
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X PUT 'https://target/ghost/api/admin/themes/evil-theme/activate' \
    -H 'Authorization: Ghost INTEGRATION_TOKEN'
  ```
- 影响：
  可立即篡改站点前台外观和模板执行环境，属于高危站点接管前置面。
- 利用前提：
  需要有效 integration token 且目标主题已存在。
- 现有防护：
  需要有效 token；主题需能通过激活校验。
- 绕过/失败原因分析：
  问题来自 token 权限过大。

### 漏洞 2: 激活操作会修改全局设置并触发缓存失效，存在显著可用性抖动风险
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  激活不仅改设置，还会导致前台模板和缓存行为变化。攻击者可重复切换主题，在短时间内造成前台显示抖动和缓存反复失效。
- 漏洞触发数据流：
  `PUT /themes/:name/activate` -> `themeService.api.activate()` -> `Settings.edit(active_theme)` -> `cacheInvalidate: true`
- 漏洞触发 URL 参数构造：
  ```http
  PUT /ghost/api/admin/themes/theme-a/activate HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  while true; do
    curl -s -X PUT 'https://target/ghost/api/admin/themes/theme-a/activate' -H 'Authorization: Ghost TOKEN' > /dev/null
    curl -s -X PUT 'https://target/ghost/api/admin/themes/theme-b/activate' -H 'Authorization: Ghost TOKEN' > /dev/null
  done
  ```
- 影响：
  可造成前台体验抖动、缓存压力和运营事故。
- 利用前提：
  需要至少两个可激活主题。
- 现有防护：
  host limit 可限制允许的自定义主题名。
- 绕过/失败原因分析：
  对允许的主题集合不需要额外绕过。

### 漏洞 3: 激活响应会带回主题错误/警告信息，放大主题内部实现情报暴露
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  返回值是 `getJSON(themeName, themeErrors)`，其中可能包含 gscan 错误/警告信息和模板信息。这会把主题内部实现缺陷和结构更多地暴露给调用方。
- 漏洞触发数据流：
  `activate()` -> `themeService.api.activate()` 返回 `themeErrors` -> `getJSON(themeName, themeErrors)` -> 响应。
- 漏洞触发 URL 参数构造：
  ```http
  PUT /ghost/api/admin/themes/theme-name/activate HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X PUT 'https://target/ghost/api/admin/themes/theme-name/activate' \
    -H 'Authorization: Ghost TOKEN'
  ```
- 影响：
  提供主题内部校验结果与实现细节，便于进一步定向审计。
- 利用前提：
  需要接口访问权限。
- 现有防护：
  生产环境会隐藏 gscan warnings，但 errors 仍可能可见。
- 绕过/失败原因分析：
  属于信息最小化不足。

## 5. 待验证点
- 需要确认 integration token 在现实部署中是否普遍被授予 themes 管理能力。
- 需要验证激活失败时前台状态是否存在短暂不一致。

## 6. 结论
`PUT /ghost/api/admin/themes/:name/activate` 是高危写面，尤其因为 integration token 可直接调用。它对前台呈现有即时影响，安全优先级很高。
