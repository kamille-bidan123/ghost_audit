# 接口审计报告

## 1. 审计入口
- 审计函数：`api.settings.download`
- 路由/URL：`GET /ghost/api/admin/settings/routes/yaml`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):79
  - [ghost/core/core/server/api/endpoints/settings.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/settings.js):164
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | `settings GET` 在 integration token allowlist 中 |

## 3. 数据流分析

1. 路由定义位于 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):79，链路为：
   - `mw.authAdminApi`
   - `http(api.settings.download)`
2. 控制器 [ghost/core/core/server/api/endpoints/settings.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/settings.js):164：
   - 设置下载文件名为 `routes.yaml`
   - 响应格式为 `plain`
   - 直接调用 `routeSettings.api.get()`
3. `routeSettings.api.get()` 由 [ghost/core/core/server/services/route-settings/index.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/route-settings/index.js) 暴露，最终进入 [ghost/core/core/server/services/route-settings/route-settings.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/route-settings/route-settings.js):131 的 `get()`。
4. `get()` 调用 `readFile(settingsPath)`，从 `content/settings/routes.yaml` 读取原始文本并直接返回；若文件不存在则返回 `[]`。
5. 权限边界上，[ghost/core/core/server/web/api/endpoints/admin/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js) 对 integration token 放行 `settings: ['GET']`，因此该下载接口可被 integration token 调用。

## 4. 漏洞列表

### 漏洞 1: Integration token 可直接下载完整 `routes.yaml`，存在站点结构与发布策略泄露风险
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `settings GET` 被 integration token allowlist 放行，而 `routes.yaml` 里通常包含集合路由、过滤规则、模板命名、数据源映射、taxonomies 等站点内部结构信息。token 一旦泄露，攻击者可无需后台会话直接获取这些配置。
- 漏洞触发数据流：
  `Authorization: Ghost <integration token>` -> `tokenPermissionCheck` 放行 `settings GET` -> `api.settings.download` -> `routeSettings.api.get()` -> 直接返回 `content/settings/routes.yaml` 原文。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/settings/routes/yaml HTTP/1.1
  Host: target
  Authorization: Ghost <integration-token>
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -L 'https://target/ghost/api/admin/settings/routes/yaml' \
    -H 'Authorization: Ghost INTEGRATION_TOKEN'
  ```
- 影响：
  泄露站点的路由布局、模板命名和内容组织方式，为后续攻击或内容枚举提供情报。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  需要认证；无匿名访问。
- 绕过/失败原因分析：
  无需绕过，权限模型本身允许此下载。

### 漏洞 2: 原始路由配置文件可被直接导出，存在配置最小暴露面不足问题
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  接口返回的是完整原始 YAML，而不是经过字段裁剪的结构化视图。即便调用方只是需要查看路由状态，也能拿到完整文件内容，包括内部命名、自定义 data 查询定义和模板绑定。
- 漏洞触发数据流：
  `GET /settings/routes/yaml` -> `routeSettings.readFile(settingsPath)` -> 原始文本响应。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/settings/routes/yaml HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -L 'https://target/ghost/api/admin/settings/routes/yaml' \
    -H 'Authorization: Ghost TOKEN' \
    -o routes.yaml
  ```
- 影响：
  增大配置泄露后可被利用的情报密度。
- 利用前提：
  需要接口访问权限。
- 现有防护：
  无字段级脱敏。
- 绕过/失败原因分析：
  这是接口设计层面的最小化不足。

### 漏洞 3: 下载接口缺少访问频率控制，可作为稳定的配置探测接口
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  该接口没有显式的 rate limit 或审计提示，攻击者可反复拉取配置并持续比对路由变化。虽然单次成本低，但对被盗 token 的滥用检测不友好。
- 漏洞触发数据流：
  重复调用 `GET /settings/routes/yaml` -> `readFile()` -> 返回最新配置。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/settings/routes/yaml HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  watch -n 2 "curl -s 'https://target/ghost/api/admin/settings/routes/yaml' -H 'Authorization: Ghost TOKEN' | sha256sum"
  ```
- 影响：
  便于持续跟踪站点配置变化。
- 利用前提：
  需要接口访问权限。
- 现有防护：
  未在该链路中看到专门频率控制。
- 绕过/失败原因分析：
  需要结合部署侧日志和网关限制进一步验证。

## 5. 待验证点
- 需要确认实际 `routes.yaml` 中是否包含足以构成高价值情报的业务规则。
- 需要确认哪些 integration token 在现实部署中会被广泛下发。
- 需要从网关或 WAF 层验证是否已有外部频率限制。

## 6. 结论
`GET /ghost/api/admin/settings/routes/yaml` 本身实现简单，但它是一个配置原文下载口。最重要的问题不是代码执行，而是 integration token 也可直接读取完整站点路由配置，导致配置泄露面偏大。
