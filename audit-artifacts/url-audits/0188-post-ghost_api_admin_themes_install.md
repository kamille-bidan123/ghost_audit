# 接口审计报告

## 1. 审计入口
- 审计函数：`api.themes.install`
- 路由/URL：`POST /ghost/api/admin/themes/install`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):220
  - [ghost/core/core/server/api/endpoints/themes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/themes.js):59
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询/请求参数 | `source` | options | string | 是 | 仅允许 `github` |
| 查询/请求参数 | `ref` | options | string | 是 | `Org/RepoName` 形式 |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 允许 `themes POST` |

## 3. 数据流分析

1. endpoint 校验 `source=github` 且 `ref` 必填。
2. 随后调用 `themeService.api.installFromGithub(frame.options.ref)`。
3. `installFromGithub()` 位于 [ghost/core/core/server/services/themes/installer.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/themes/installer.js)：
   - 将 `ref` 按 `org/repo` 拆分并转小写
   - 生成 `https://api.github.com/repos/${org}/${repo}/zipball`
   - 下载 ZIP 到随机临时目录
   - 调用 `setFromZip(zip)` 进入主题 ZIP 校验/安装链路
4. 安装成功后可能设置 `X-Cache-Invalidate: /*`，并发出 `theme.uploaded` 事件。
5. integration token allowlist 允许 `themes POST`，因此该安装接口可被 integration token 调用。

## 4. 漏洞列表

### 漏洞 1: Integration token 可直接从 GitHub 安装主题，存在高危供应链写面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  一旦 integration token 泄露，攻击者可以提交任意 `org/repo`（受 host limit 约束）触发远程主题下载和安装。主题一旦通过校验并后续被激活，就会进入前台模板执行面。
- 漏洞触发数据流：
  `Authorization: Ghost <integration token>` -> `themes POST` 放行 -> `installFromGithub(ref)` -> GitHub 下载 ZIP -> `setFromZip()` 安装到 themes 目录。
- 漏洞触发 URL 参数构造：
  ```http
  POST /ghost/api/admin/themes/install?source=github&ref=org/repo HTTP/1.1
  Host: target
  Authorization: Ghost <integration-token>
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X POST 'https://target/ghost/api/admin/themes/install?source=github&ref=org/repo' \
    -H 'Authorization: Ghost INTEGRATION_TOKEN'
  ```
- 影响：
  可把供应链攻击直接带入站点主题目录，是高危写面。
- 利用前提：
  需要有效 integration token，且目标主题通过限制。
- 现有防护：
  只允许 GitHub；`customThemes` host limit 可限制允许主题。
- 绕过/失败原因分析：
  对允许的仓库无需额外绕过。

### 漏洞 2: 远程下载 ZIP 并进入主题解压校验链，存在 SSRF/下载 DoS/压缩炸弹复合风险
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口会主动对外请求 GitHub API，下载 ZIP 到 `/tmp`，再走 ZIP 校验和提取链路。若仓库内容极大、ZIP 恶意构造或 GitHub 侧出现边界行为，可能放大临时磁盘、CPU 和解压成本。
- 漏洞触发数据流：
  `themes/install` -> `request(zipUrl, responseType:'buffer')` -> `fs.writeFile(downloadPath)` -> `setFromZip(zip)` -> `gscan.checkZip()`
- 漏洞触发 URL 参数构造：
  ```http
  POST /ghost/api/admin/themes/install?source=github&ref=org/large-repo HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X POST 'https://target/ghost/api/admin/themes/install?source=github&ref=org/large-repo' \
    -H 'Authorization: Ghost TOKEN'
  ```
- 影响：
  可能带来下载、写盘和解压处理上的 DoS 压力。
- 利用前提：
  需要后台权限或 integration token。
- 现有防护：
  仅允许 GitHub；最终会删除临时目录。
- 绕过/失败原因分析：
  风险主要来自远程 ZIP 处理链路本身。

### 漏洞 3: `ref` 可被用来枚举组织/仓库可安装性，形成供应链探测接口
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  对不存在仓库会返回特定 `repoDoesNotExist` 错误；对被 host limit 阻止的仓库则可能返回另一类错误。攻击者可据此探测哪些官方/第三方主题仓库在当前实例上可安装。
- 漏洞触发数据流：
  `ref` -> `installFromGithub()` -> 不同错误分支（404 / HostLimitError / 成功）。
- 漏洞触发 URL 参数构造：
  ```http
  POST /ghost/api/admin/themes/install?source=github&ref=tryghost/casper HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i -X POST 'https://target/ghost/api/admin/themes/install?source=github&ref=tryghost/casper' \
    -H 'Authorization: Ghost TOKEN'
  ```
- 影响：
  有助于枚举供应链白名单和已知主题来源。
- 利用前提：
  需要接口访问权限。
- 现有防护：
  无统一错误语义。
- 绕过/失败原因分析：
  更多是信息枚举问题。

## 5. 待验证点
- 需要确认 `request()` 的超时/大小限制和 ZIP 校验链的具体防护。
- 需要验证 host limit 策略在实际部署中的覆盖情况。

## 6. 结论
`POST /ghost/api/admin/themes/install` 是最值得重点审计的主题接口之一。它把远程下载、ZIP 处理和主题写入串成了一条高危供应链链路，并且 integration token 也能调用。
