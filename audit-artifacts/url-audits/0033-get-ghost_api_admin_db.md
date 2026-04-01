# 接口审计报告

## 1. 审计入口
- 审计函数：`api.db.exportContent`
- 路由/URL：`GET /ghost/api/admin/db`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:240`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Query | `include` | `frame.options.withRelated` | 表名列表 | 是 | 控制导出范围 |
| Query | `filename` | `frame.options.filename` | 文件名 | 是 | 读取已有备份文件 |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):240 注册为 `GET /ghost/api/admin/db`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/db.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/db.js):35 的 `exportContent`：
   - 接受 `include` 与 `filename`
   - `permissions: true`
   - 若存在 `frame.options.filename`，执行 `dbBackup.readBackup(frame.options.filename)`
   - 否则执行 `exporter.doExport({include: frame.options.withRelated})`
3. 响应 header 通过同文件设置为附件下载，文件名默认为 `exporter.fileName()`。
4. 输出 serializer 见 [ghost/core/core/server/api/endpoints/utils/serializers/output/db.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/db.js):10，会把导出内容放入 `frame.response.db[0]`。
5. 该接口既可以实时导出当前内容，也可以按 `filename` 读取已存在的备份文件。

## 4. 漏洞列表

### 漏洞 1: `filename` 参数进入备份读取链路，存在待验证的路径遍历/任意文件读取面
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  endpoint 在收到 `filename` 时会直接调用 `dbBackup.readBackup(frame.options.filename)`。当前静态审计还未下钻到 `readBackup()` 对文件名的归一化与目录约束逻辑，因此需要警惕路径遍历、相对路径或符号链接导致的任意文件读取。
- 漏洞触发数据流：
  `GET /ghost/api/admin/db?filename=...`
  -> `api.db.exportContent`
  -> `dbBackup.readBackup(filename)`
  -> 返回读取到的文件内容
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/db?filename=backup-2026-03-31.json HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/db?filename=backup-2026-03-31.json' \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  若 `filename` 约束不足，可能扩大为读取任意备份或任意文件。
- 利用前提：
  需要后台权限。
- 现有防护：
  `include` 有 allowlist，但 `filename` 路径在当前代码段未见显式白名单。

### 漏洞 2: DB 导出接口可一次性导出全站内容，是高价值数据外流面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  未带 `filename` 时，接口直接调用 `exporter.doExport()` 导出站点内容。与删除接口类似，它对后台 token/session 直接开放，没有额外的人机确认或二次验证。一旦后台凭证泄露，攻击者可用一条请求打包导出高价值内容资产。
- 漏洞触发数据流：
  `GET /ghost/api/admin/db`
  -> `api.db.exportContent`
  -> `exporter.doExport(...)`
  -> 下载站点内容导出包
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/db HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -L 'https://target/ghost/api/admin/db' \
  -H 'Authorization: Ghost REDACTED' \
  -o ghost-export.json
```
- 影响：
  可直接导出站点内容与关联配置，是典型高价值数据外流面。
- 利用前提：
  需要有效后台权限。
- 现有防护：
  仅后台鉴权。

## 5. 待验证点
- `dbBackup.readBackup()` 是否对 `filename` 做 basename/目录约束。
- 导出包是否包含成员、邮件、集成等高敏感对象，具体范围取决于 `exporter.BACKUP_TABLES` 与 serializer。
- integration token 是否能访问此接口。

## 6. 结论
该接口是高敏感数据导出面。最直接的风险是凭证泄露后的全站内容外流；其次需要继续确认 `filename` 路径是否存在文件读取边界问题。
