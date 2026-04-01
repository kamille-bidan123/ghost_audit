# 接口审计报告

## 1. 审计入口
- 审计函数：`api.themes.readActive`
- 路由/URL：`GET /ghost/api/admin/themes/active`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):209
  - [ghost/core/core/server/api/endpoints/themes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/themes.js):21
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 不允许 `themes GET` |

## 3. 数据流分析

1. endpoint 从 `settingsCache.get('active_theme')` 读取当前主题名。
2. 然后调用 `themeService.api.getThemeErrors(themeName)` 取 gscan 缓存的 errors/warnings。
3. 最终通过 `themeService.api.getJSON(themeName, themeErrors)` 返回单主题 JSON。
4. `getJSON()` 会附加：
   - 主题 package 元数据
   - 当前主题的 `warnings/errors`
   - 若主题已加载，还会附加 `customTemplates`

## 4. 漏洞列表

### 漏洞 1: 活动主题详情接口暴露当前主题 errors/warnings 与 customTemplates，情报价值高
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口不只是告诉调用方“当前主题是谁”，还会返回 gscan 检查结果和活动主题的 `customTemplates`。这会直接暴露主题校验缺陷、模板命名和内部结构。
- 漏洞触发数据流：
  `GET /themes/active` -> `getThemeErrors(active_theme)` -> `getJSON(themeName, themeErrors)` -> 响应包含 errors/warnings/customTemplates。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/themes/active HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/themes/active' \
    -H 'Authorization: Ghost STAFF_TOKEN'
  ```
- 影响：
  为后续主题漏洞利用或模板审计提供高价值情报。
- 利用前提：
  需要后台权限。
- 现有防护：
  integration token 不可调用；生产环境会隐藏 warnings。
- 绕过/失败原因分析：
  errors 和模板信息仍可能可见。

### 漏洞 2: 当前主题校验结果可被用于识别可利用的已知主题缺陷
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  gscan 返回的问题类型、版本兼容性错误等信息会帮助攻击者缩小利用方向，尤其是当错误指向 Handlebars 模板、缺失 helper 或危险结构时。
- 漏洞触发数据流：
  `getThemeErrors()` 从缓存或即时检查拿到结果 -> `getJSON()` 返回给前端。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/themes/active HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/themes/active' \
    -H 'Authorization: Ghost TOKEN' | jq .
  ```
- 影响：
  提升定向审计与利用效率。
- 利用前提：
  需要后台权限。
- 现有防护：
  仅限已认证调用方。
- 绕过/失败原因分析：
  属于情报暴露，不是权限绕过。

### 漏洞 3: 可被用作当前主题变更监控接口
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  接口可低成本轮询，实时发现主题切换、模板变化和校验错误变化。
- 漏洞触发数据流：
  重复 `GET /themes/active` -> 当前主题详情返回。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/themes/active HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  watch -n 5 "curl -s 'https://target/ghost/api/admin/themes/active' -H 'Authorization: Ghost TOKEN' | sha256sum"
  ```
- 影响：
  便于持续监控主题变更事件。
- 利用前提：
  需要后台权限。
- 现有防护：
  未见显式 rate limit。
- 绕过/失败原因分析：
  更多是侦察能力问题。

## 5. 待验证点
- 需要抓取真实响应确认 errors/warnings 的具体字段。

## 6. 结论
`GET /ghost/api/admin/themes/active` 的核心风险是把当前主题最敏感的实现情报集中返回，包括模板、错误和元数据，是高价值侦察口。
