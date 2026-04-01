# 接口审计报告

## 1. 审计入口
- 审计函数：`api.themes.upload`
- 路由/URL：`POST /ghost/api/admin/themes/upload`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):214
  - [ghost/core/core/server/api/endpoints/themes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/themes.js):91
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 文件上传 | `file` | multipart/form-data | ZIP | 是 | `upload.validation({type:'themes'})` |
| 文件名 | `frame.file.originalname` | 上传元数据 | string | 是 | 最终进入主题名派生 |
| 文件内容 | `frame.file.path` | 临时文件 | bytes | 是 | 进入 `setFromZip()` |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 允许 `themes POST` |

## 3. 数据流分析

1. 路由链路为：
   - `upload.single('file')`
   - `upload.validation({type:'themes'})`
   - `api.themes.upload`
2. `upload.validation({type:'themes'})` 仅校验 ZIP MIME/扩展名。
3. endpoint 将 `frame.file.originalname` 传入 `zip.name`，再调用 `themeService.api.setFromZip(zip)`。
4. `setFromZip()` 位于 [ghost/core/core/server/services/themes/storage.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/themes/storage.js)：
   - 从 ZIP 文件名派生 `themeName`
   - `validate.checkSafe(themeName, zip, true)` 调用 gscan 校验 ZIP
   - 若已有同名主题，先重命名旧主题为备份名
   - 保存新主题到 themes 目录
   - 若覆盖的是当前 active 主题，还会 `activateFromAPIOverride()`
5. 失败时尝试恢复备份；finally 中删除 extracted dir 和 backup。
6. integration token allowlist 允许 `themes POST`，因此该上传接口可被 integration token 直接调用。

## 4. 漏洞列表

### 漏洞 1: Integration token 可直接上传并安装主题 ZIP，属于高危模板写入面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  主题 ZIP 上传会把攻击者提供的主题包写入 `content/themes`，并可能覆盖现有主题。只要 token 泄露，攻击者就能把恶意模板资产植入站点。
- 漏洞触发数据流：
  `themes/upload` -> `upload.single()` -> `upload.validation(type:themes)` -> `setFromZip(zip)` -> 主题写入磁盘。
- 漏洞触发 URL 参数构造：
  ```http
  POST /ghost/api/admin/themes/upload HTTP/1.1
  Host: target
  Authorization: Ghost <integration-token>
  Content-Type: multipart/form-data
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X POST 'https://target/ghost/api/admin/themes/upload' \
    -H 'Authorization: Ghost INTEGRATION_TOKEN' \
    -F 'file=@/tmp/evil-theme.zip;type=application/zip'
  ```
- 影响：
  为前台模板执行和持久化 XSS/RCE 审计面打开入口，风险极高。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  有 gscan 校验和 host limit。
- 绕过/失败原因分析：
  对可通过校验的主题 ZIP 不需要额外绕过。

### 漏洞 2: 上传链路允许覆盖现有主题，且覆盖当前 active 主题时会直接触发激活覆盖
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  若主题同名，旧主题会先被 rename 成备份，再保存新主题。若覆盖的是当前激活主题，会执行 `activateFromAPIOverride()`。这意味着一次上传就可以直接替换前台正在运行的主题实现。
- 漏洞触发数据流：
  同名 ZIP -> `themeExists=true` -> 旧主题 `rename()` -> 新主题 `save()` -> `overrideTheme=true` 时 `activateFromAPIOverride()`
- 漏洞触发 URL 参数构造：
  ```http
  POST /ghost/api/admin/themes/upload HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X POST 'https://target/ghost/api/admin/themes/upload' \
    -H 'Authorization: Ghost TOKEN' \
    -F 'file=@/tmp/current-active-theme.zip;type=application/zip'
  ```
- 影响：
  可即时接管当前前台主题实现，影响极大。
- 利用前提：
  需要知道活动主题或目标主题名。
- 现有防护：
  失败时会尝试恢复备份。
- 绕过/失败原因分析：
  对成功校验的 ZIP，无需额外绕过。

### 漏洞 3: ZIP 处理链存在明显资源消耗面，适合用大包/复杂包触发 DoS
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `upload.validation` 只看类型；真正的深度处理在 `gscan.checkZip()`、解压、校验和保存阶段完成。超大 ZIP、复杂目录结构或压缩比异常的 ZIP 都可能带来临时磁盘与 CPU 压力。
- 漏洞触发数据流：
  上传大 ZIP -> `/tmp` 写盘 -> `gscan.checkZip()`/keepExtractedDir -> `ThemeStorage.save()` -> finally 清理。
- 漏洞触发 URL 参数构造：
  ```http
  POST /ghost/api/admin/themes/upload HTTP/1.1
  Host: target
  Content-Type: multipart/form-data
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X POST 'https://target/ghost/api/admin/themes/upload' \
    -H 'Authorization: Ghost TOKEN' \
    -F 'file=@/tmp/huge-theme.zip;type=application/zip'
  ```
- 影响：
  可能造成临时目录写满、解压和校验成本升高。
- 利用前提：
  需要后台权限或 integration token。
- 现有防护：
  gscan 会拒绝 fatal 主题错误。
- 绕过/失败原因分析：
  资源消耗发生在校验失败前。

## 5. 待验证点
- 需要实测大 ZIP/压缩炸弹样本在当前链路中的资源占用。
- 需要验证 gscan 对 Zip Slip 等解压边界的覆盖程度。

## 6. 结论
`POST /ghost/api/admin/themes/upload` 是 Ghost 最敏感的管理面接口之一。它同时具备高危写面、当前主题覆盖和 ZIP 处理 DoS 三种风险，应优先审计。
