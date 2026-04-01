# 接口审计报告

## 1. 审计入口
- 审计函数：`api.authentication.isSetup`
- 路由/URL：`GET /ghost/api/admin/authentication/setup`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:292`
- 认证要求：公开接口，无后台认证

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| URL | Path | HTTP Path | 固定路径 | 否 | 无路径参数 |
| 查询参数 | 无 | Query | 无 | 否 | 该接口不消费业务参数 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):292 注册为 `GET /ghost/api/admin/authentication/setup`，直接映射到 `http(api.authentication.isSetup)`。
2. 该接口未使用 `mw.authAdminApi`，属于公开 admin API endpoint。
3. 业务逻辑在 [ghost/core/core/server/api/endpoints/authentication.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/authentication.js):107 的 `isSetup`：
   - 调用 `auth.setup.checkIsSetup()`
   - 返回对象：
     - `status: isSetup`
     - `title: config.title`
     - `name: config.user_name`
     - `email: config.user_email`
4. `checkIsSetup()` 位于 [ghost/core/core/server/services/auth/setup.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/setup.js):31，最终调用 `models.User.isSetup()` 判断系统是否完成初始化。
5. 敏感操作点：
   - 向未认证调用方公开返回站点 setup 状态
   - 在未 setup 场景下返回默认 owner 信息字段 `name`、`email`
   - 按设计帮助安装向导判断是否需要进入初始化流程

## 4. 漏洞列表

### 漏洞 1: 安装期敏感信息泄露
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  接口在未认证情况下返回 `status`、`title`、`name`、`email`。如果系统尚未完成 setup，或者部署过程中保留了默认/预配置信息，这个接口可能把安装期 owner 邮箱和名称暴露给外部调用方。
- 漏洞触发数据流：
  `GET /ghost/api/admin/authentication/setup`
  -> `api.authentication.isSetup`
  -> `auth.setup.checkIsSetup()`
  -> 返回 `config.user_name` 与 `config.user_email`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/authentication/setup HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/authentication/setup'
```
- 影响：
  泄露部署阶段的管理员候选邮箱、名称和站点标题，可用于社工、定向钓鱼和资产画像。
- 利用前提：
  目标站点处于未 setup 或暴露了相关默认配置值。
- 现有防护：
  无认证要求；这本身是产品设计的一部分。
- 绕过/失败原因分析：
  若站点已经 setup 完成，字段可能不再携带敏感安装期值，影响会下降。

## 5. 待验证点
- 在已 setup 与未 setup 两种状态下，返回体字段差异。
- `config.user_email` 在生产环境是否默认为空，还是可能保留真实安装邮箱。
- 该接口是否会被前端安装流程以外的第三方脚本频繁调用。

## 6. 结论
该接口未见注入、鉴权绕过或状态修改问题，但它公开暴露安装状态和潜在的安装期管理员信息，属于轻度信息泄露面。建议评估是否需要减少返回字段，尤其是 `email`。
