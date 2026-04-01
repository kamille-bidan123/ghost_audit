# 接口审计报告

## 1. 审计入口
- 审计函数：`api.themes.destroy`
- 路由/URL：`DELETE /ghost/api/admin/themes/:name`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):228
  - [ghost/core/core/server/api/endpoints/themes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/themes.js):141
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `name` | URL path | string | 是 | 主题名 |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 不允许 `themes DELETE` |

## 3. 数据流分析

1. `api.themes.destroy` 接收 `name` 并直接调用 `themeService.api.destroy(themeName)`。
2. `themeService.api.destroy()` 位于 [ghost/core/core/server/services/themes/storage.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/themes/storage.js)：
   - 拒绝删除默认主题 `casper/source`
   - 拒绝删除当前 `active_theme`
   - 从 `theme list` 中查找主题
   - `ThemeStorage.delete(themeName)` 删除 `content/themes/<name>`
   - `list.del(themeName)` 从内存主题列表移除
3. 删除成功会返回 204，并带 `cacheInvalidate: true`。

## 4. 漏洞列表

### 漏洞 1: 主题删除是高影响写面，可直接摧毁站点展示资产
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  一旦请求通过权限检查，接口会删除目标主题目录。虽然不能删默认主题和当前激活主题，但仍可清空备用主题或待切换主题，影响灾备、回滚和多主题运营。
- 漏洞触发数据流：
  `DELETE /themes/:name` -> `themeService.api.destroy()` -> `ThemeStorage.delete(themeName)` -> 从磁盘移除主题目录。
- 漏洞触发 URL 参数构造：
  ```http
  DELETE /ghost/api/admin/themes/custom-theme HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X DELETE 'https://target/ghost/api/admin/themes/custom-theme' \
    -H 'Authorization: Ghost STAFF_TOKEN'
  ```
- 影响：
  可破坏备用主题和回滚能力，属于高影响管理面写操作。
- 利用前提：
  需要后台权限。
- 现有防护：
  禁止删除默认主题和当前激活主题。
- 绕过/失败原因分析：
  对非激活自定义主题不需要额外绕过。

### 漏洞 2: 删除操作会修改文件系统和内存主题列表，存在运维回滚面拒绝服务风险
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口不仅删除目录，还会从内存 `theme list` 移除主题。若攻击者批量删除备用主题，管理员即使发现异常，也需要重新上传主题包才能恢复。
- 漏洞触发数据流：
  `DELETE` -> `fs.remove(content/themes/<name>)` -> `list.del(themeName)`。
- 漏洞触发 URL 参数构造：
  ```http
  DELETE /ghost/api/admin/themes/backup-theme HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  for name in blue red legacy; do
    curl -s -X DELETE "https://target/ghost/api/admin/themes/$name" \
      -H 'Authorization: Ghost TOKEN'
  done
  ```
- 影响：
  放大攻击后恢复成本，造成主题回滚面拒绝服务。
- 利用前提：
  需要存在多个自定义主题。
- 现有防护：
  无软删除或回收站机制。
- 绕过/失败原因分析：
  这是功能设计上的高风险写面。

### 漏洞 3: 主题名存在性可通过响应差异直接枚举
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  存在主题时执行删除，不存在时抛 `NotFoundError`，默认主题和活动主题又有不同错误分支。攻击者可借此枚举主题名和当前激活主题状态。
- 漏洞触发数据流：
  `name` -> `destroy()` 中不同分支 -> 404/ValidationError/204 响应差异。
- 漏洞触发 URL 参数构造：
  ```http
  DELETE /ghost/api/admin/themes/guessed-theme HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -i -X DELETE 'https://target/ghost/api/admin/themes/casper' \
    -H 'Authorization: Ghost TOKEN'
  ```
- 影响：
  提供主题存在性与状态侦察侧信道。
- 利用前提：
  需要后台权限。
- 现有防护：
  无统一错误语义。
- 绕过/失败原因分析：
  主要是信息枚举问题。

## 5. 待验证点
- 需要确认哪些 staff 角色可调用主题删除接口。
- 需要验证删除后前台/后台缓存刷新行为。

## 6. 结论
`DELETE /ghost/api/admin/themes/:name` 是明显的高影响写面。它的主要风险不是实现漏洞，而是主题资产本身价值很高，删除动作会直接伤害回滚与展示能力。
