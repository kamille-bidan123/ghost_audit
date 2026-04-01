# 接口审计报告

## 1. 审计入口
- 审计函数：`api.db.backupContent`
- 路由/URL：`POST /ghost/api/admin/db/backup`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):248
  - [ghost/core/core/server/api/endpoints/db.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/db.js):15
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `include` | `frame.options.include` | string/list | 是 | 受 `exporter.BACKUP_TABLES` 白名单限制 |
| 查询参数 | `filename` | `frame.options.filename` | string | 是 | 仅在 `exportContent` 路径使用，本接口不使用 |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | 影响访问权限 |
| 请求头 | Origin / Host / CORS 相关 | middleware | HTTP headers | 是 | 参与鉴权/跨域/跳转逻辑 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):248 定义，执行链为 `mw.authAdminApi -> http(api.db.backupContent)`。
2. `mw.authAdminApi` 位于 [ghost/core/core/server/web/api/endpoints/admin/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):98，包含后台认证、授权、CORS、URL 重定向、prettyUrls 与 `tokenPermissionCheck`。
3. `tokenPermissionCheck` 中 `db: ['GET', 'POST']` 在 allowlist 内，因此 integration token 也允许调用 `POST /db/backup`。
4. 控制器在 [ghost/core/core/server/api/endpoints/db.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/db.js):15 定义 `backupContent`：
   - 将 `frame.options.withRelated` 复制到 `frame.options.include`
   - 通过 `dbBackup.backup(frame.options)` 执行实际备份
5. `dbBackup.backup()` 在 [ghost/core/core/server/data/db/backup.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/data/db/backup.js):39：
   - `exporter.fileName(options)` 生成备份文件名
   - `exporter.doExport(options)` 导出 JSON 数据
   - `writeExportFile()` 将文件写入 `content/data/<filename>`
   - 返回实际写入路径 `filePath`
6. `writeExportFile()` 在同文件 :13 使用 `path.resolve(urlJoin(contentPath, 'data', exportResult.filename))` 组装最终磁盘路径并写入 JSON。
7. 输出序列化在 [ghost/core/core/server/api/endpoints/utils/serializers/output/db.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/db.js):4，`backupContent(filename, ...)` 会把控制器返回值直接放进 `db: [{filename: filename}]`。
8. 由于 `dbBackup.backup()` 返回的是磁盘绝对路径而非逻辑文件名，序列化结果极可能把服务器本地绝对路径暴露给调用者。

## 4. 漏洞列表

### 漏洞 1: 备份接口响应暴露服务器本地绝对路径
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `dbBackup.backup()` 返回的是备份文件在服务器文件系统中的 `filePath`，而输出序列化器 `backupContent()` 未做裁剪，直接把该值作为 `filename` 返回。这会向已认证调用方泄露 Ghost 实例的实际磁盘路径结构，例如 `content` 目录的绝对位置。
- 漏洞触发数据流：
  `POST /ghost/api/admin/db/backup` -> `api.db.backupContent` -> `dbBackup.backup()` -> `writeExportFile()` 返回绝对路径 -> `serializers/output/db.js backupContent()` -> API JSON 响应。
- 漏洞触发 URL 参数构造：
  ```http
  POST /ghost/api/admin/db/backup HTTP/1.1
  Host: target
  Authorization: Ghost <token>
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X POST 'https://target/ghost/api/admin/db/backup' \
    -H 'Authorization: Ghost TOKEN' | jq .
  ```
  预期观察点：
  ```json
  {
    "db": [
      {
        "filename": "/absolute/path/to/content/data/ghost.2026-03-31.json"
      }
    ]
  }
  ```
- 影响：
  泄露服务器目录结构，便于后续本地文件读取、路径遍历、备份文件预测或运维路径情报收集。
- 利用前提：
  需要有效后台 session、staff token 或 integration token。
- 现有防护：
  后台鉴权与 token allowlist。
- 绕过/失败原因分析：
  这不是绕过型问题，而是返回值设计不当。

### 漏洞 2: Integration token 允许触发数据库备份，扩大高影响运维能力暴露面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `tokenPermissionCheck` 明确允许 `db: ['GET', 'POST']`。这意味着 integration token 不仅能读数据，还能主动触发服务器写入备份文件。若 integration token 泄露，攻击者可反复触发备份，制造敏感数据副本与磁盘占用。
- 漏洞触发数据流：
  `Authorization: Ghost <integration token>` -> `mw.authAdminApi` -> `tokenPermissionCheck` 命中 `db POST` -> `api.db.backupContent` -> `dbBackup.backup()` 写文件到 `content/data`。
- 漏洞触发 URL 参数构造：
  ```http
  POST /ghost/api/admin/db/backup HTTP/1.1
  Host: target
  Authorization: Ghost <integration-token>
  ```
- 漏洞利用脚本或命令行：
  ```bash
  for i in $(seq 1 20); do
    curl -s -X POST 'https://target/ghost/api/admin/db/backup' \
      -H 'Authorization: Ghost INTEGRATION_TOKEN' >/dev/null
  done
  ```
- 影响：
  可重复生成备份文件，增加敏感数据副本数量并消耗磁盘；也把高影响运维动作赋给了更易分发的集成凭证。
- 利用前提：
  需要泄露的 integration token。
- 现有防护：
  需要合法 token；可通过 `disableJSBackups` 关闭此能力。
- 绕过/失败原因分析：
  这是权限设计问题，不是过滤绕过。

## 5. 待验证点
- 需要确认 `exporter.fileName()` 是否存在时间戳粒度竞争，反复调用时能否稳定产出大量文件。
- 需要评估 `content/data` 目录是否暴露给其他运维流程、备份同步或下载能力，从而放大该接口影响。

## 6. 结论
该接口没有明显的注入或路径遍历链路，但存在两个实际问题：一是响应中暴露服务器绝对路径；二是 integration token 被允许执行高影响备份动作。整体更偏“权限与信息暴露”风险，而非直接代码执行风险。
