# 接口审计报告

## 1. 审计入口
- 审计函数：`api.themes.download`
- 路由/URL：`GET /ghost/api/admin/themes/:name/download`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):205
  - [ghost/core/core/server/api/endpoints/themes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/themes.js):122
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `name` | URL path | string | 是 | 主题名 |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 不允许 `themes GET` |

## 3. 数据流分析

1. endpoint 校验 `name` 后调用 `themeService.api.getZip(themeName)`。
2. `getZip()` 在 [ghost/core/core/server/services/themes/storage.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/themes/storage.js)：
   - 先检查主题是否存在于 list
   - 然后委托 `ThemeStorage.serve({name})`
3. `ThemeStorage.serve()` 位于 [ghost/core/core/server/services/themes/theme-storage.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/themes/theme-storage.js)：
   - 把 `content/themes/<name>` 压缩到 `/tmp/<random>/<name>.zip`
   - 设置下载响应头
   - 通过文件流返回 ZIP
   - finally 删除临时目录

## 4. 漏洞列表

### 漏洞 1: 接口可下载完整主题源码，存在高价值模板与前端逻辑泄露风险
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口不是下载元数据，而是下载完整主题 ZIP。任何具备后台权限的操作者都可以获得模板、静态资源、客户端脚本和主题配置，从而离线分析主题漏洞或复制站点前端。
- 漏洞触发数据流：
  `GET /themes/:name/download` -> `ThemeStorage.serve()` -> `compress(themePath, zipPath)` -> ZIP 流下载。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/themes/theme-name/download HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -L 'https://target/ghost/api/admin/themes/theme-name/download' \
    -H 'Authorization: Ghost STAFF_TOKEN' \
    -o theme.zip
  ```
- 影响：
  泄露主题完整实现，显著提升后续 XSS/模板/供应链审计效率。
- 利用前提：
  需要后台权限。
- 现有防护：
  integration token 不可调用。
- 绕过/失败原因分析：
  这是接口设计决定的强信息暴露面。

### 漏洞 2: 每次下载都实时压缩主题目录，存在 CPU/IO 资源消耗与可用性风险
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  下载不是读取现成 ZIP，而是每次请求都重新压缩主题目录到临时文件。大主题、多次下载或并发下载会放大 CPU、磁盘 IO 和 `/tmp` 使用。
- 漏洞触发数据流：
  `GET /themes/:name/download` -> `compress(themePath, zipPath)` -> `fs.createReadStream(zipPath)` -> finally 删除临时目录。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/themes/theme-name/download HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  seq 1 20 | xargs -I{} -P 10 curl -s \
    'https://target/ghost/api/admin/themes/theme-name/download' \
    -H 'Authorization: Ghost TOKEN' -o /dev/null
  ```
- 影响：
  在大主题或并发场景下会带来明显资源消耗。
- 利用前提：
  需要后台权限。
- 现有防护：
  临时目录名随机，避免简单冲突。
- 绕过/失败原因分析：
  风险来自按需压缩策略本身。

### 漏洞 3: 响应差异可用于主题名存在性枚举
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `getZip()` 对不存在主题返回 `BadRequestError`，对存在主题返回 ZIP 流。攻击者可据此枚举主题名。
- 漏洞触发数据流：
  `name` -> `list.get(themeName)` -> 不同响应路径。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/themes/guessed/download HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i 'https://target/ghost/api/admin/themes/guessed/download' \
    -H 'Authorization: Ghost TOKEN'
  ```
- 影响：
  提供主题存在性枚举信号。
- 利用前提：
  需要后台权限。
- 现有防护：
  无统一错误语义。
- 绕过/失败原因分析：
  更多是信息枚举问题。

## 5. 待验证点
- 需要确认主题 ZIP 中是否包含额外敏感构建文件或 sourcemap。
- 需要在大主题上测试重复下载的资源成本。

## 6. 结论
`GET /ghost/api/admin/themes/:name/download` 是高价值源码泄露口，且每次下载都会实时压缩目录，兼具情报风险和 DoS 面。
