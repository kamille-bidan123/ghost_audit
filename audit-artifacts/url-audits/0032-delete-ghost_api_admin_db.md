# 接口审计报告

## 1. 审计入口
- 审计函数：`api.db.deleteAllContent`
- 路由/URL：`DELETE /ghost/api/admin/db`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:247`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Header | `Authorization` | Header | `Ghost <jwt>` | 是 | Admin API token |
| Cookie | `ghost-admin-api-session` | Header | Session Cookie | 是 | 后台 session |
| Header | `Origin` / `Referrer` | Header | URL | 是 | session 鉴权时参与来源绑定 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):247 注册为 `DELETE /ghost/api/admin/db`，中间件为 `mw.authAdminApi`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/db.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/db.js):118 的 `deleteAllContent`：
   - `permissions: true`
   - 先 `await dbBackup.backup()`
   - 再在事务中删除帖子与标签
3. 删除逻辑位于同文件：
   - `models.Post.findAll({columns:'id', context:{internal:true}, destroyAll:true, transacting})`
   - 对所有 post 调用 `models.Post.destroy(...)`
   - 对所有 tag 调用 `models.Tag.destroy(...)`
4. 返回通过 [ghost/core/core/server/api/endpoints/utils/serializers/output/db.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/db.js):26 序列化为空 `db: []`，HTTP `204`。
5. 该接口是高破坏性后台运维能力，执行前会触发一次自动备份。

## 4. 漏洞列表

### 漏洞 1: 高破坏性“全站清空”能力对 Admin API token 同样开放，凭证泄露即站点级毁灭
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口没有额外的二次确认、口令复核、CSRF token、操作审计 nonce 或 owner-only 约束，完全依赖 `mw.authAdminApi`。一旦后台 session 或 Admin API token 被窃取，攻击者可直接调用本接口清空站点核心内容。对高破坏性运维操作而言，这属于防御纵深不足。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/db`
  -> `mw.authAdminApi`
  -> `api.db.deleteAllContent`
  -> `dbBackup.backup()`
  -> transaction
  -> `models.Post.destroy(...)`
  -> `models.Tag.destroy(...)`
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/db HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/db' \
  -X DELETE \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  可直接摧毁站点内容资产，是典型站点级破坏面。
- 利用前提：
  需要有效后台 token 或 session。
- 现有防护：
  仅后台鉴权，执行前自动备份。
- 修复建议：
  为 destructive 操作增加 owner-only 限制、二次确认与近期身份再验证。

### 漏洞 2: 自动备份在删除前执行，备份文件成为额外敏感副本
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  接口在清空前无条件调用 `dbBackup.backup()`。这能提升可恢复性，但也意味着每次删除操作都会产生一份新的数据库备份副本。若备份存储目录、下载接口或文件清理策略存在问题，删除动作本身反而会制造新的高敏感资产。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/db`
  -> `dbBackup.backup()`
  -> 生成备份文件
  -> 再执行删除
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/db HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/db' \
  -X DELETE \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  若备份文件保护不足，删除动作可能额外留下可下载或可窃取的内容副本。
- 利用前提：
  需结合备份读取面或主机访问面。
- 现有防护：
  当前审计范围内未看到备份访问控制细节。

## 5. 待验证点
- 哪些角色或 integration token 可调用 `permissions: true` 的 DB 删除接口。
- 删除操作是否有后台审计日志、告警或异步恢复入口。
- `dbBackup.backup()` 生成文件的路径、权限与可下载面。

## 6. 结论
该接口的核心问题不是实现缺陷，而是“极高破坏性操作仅靠普通后台鉴权保护”。在凭证泄露或后台 XSS 场景中，它会立即转化为站点级破坏能力，应视为高敏感接口。
