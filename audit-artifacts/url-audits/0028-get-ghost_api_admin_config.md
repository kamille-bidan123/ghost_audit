# 接口审计报告

## 1. 审计入口
- 审计函数：`api.config.read`
- 路由/URL：`GET /ghost/api/admin/config`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:24`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理鉴权链 | `Ghost <jwt>` | 是 | token 或 session |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 请求头 | `Origin` | CORS / 来源绑定 | URL | 是 | 间接参与鉴权 |
| 查询参数 | 任意 | `req.query` | query string | 是 | 本接口未直接消费 |

## 3. 数据流分析
1. 路由定义于 `routes.js:24`：`router.get('/config', mw.authAdminApi, http(api.config.read))`。
2. `mw.authAdminApi` 会执行后台认证与 `tokenPermissionCheck`。
3. `tokenPermissionCheck` 对 integration token 允许 `config: ['GET']`。
4. endpoint 见 `ghost/core/core/server/api/endpoints/config.js`，`read.query()` 直接返回 `publicConfig.config`。
5. `publicConfig.config` 由 `ghost/core/core/server/services/public-config/config.js` 构造，包含：
   - `version`
   - `environment`
   - `database`
   - `mail`
   - `labs`
   - `clientExtensions`
   - `stripeDirect`
   - `mailgunIsConfigured`
   - `emailAnalytics`
   - `hostSettings`
   - `tenor`
   - `pintura`
   - `signupForm`
   - `security`
   - 可选 `stats` / `featurebase`
6. 该接口不是“敏感 secret 直接泄露”，但会返回大量部署与功能开关信息。

## 4. 漏洞列表

### 漏洞 1: integration token 可读取部署与功能配置，存在高价值环境情报暴露
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  虽然返回的是“public-config”，但它在 Admin API 下暴露给 integration token，且内容包含环境、数据库类型、邮件通道、实验开关、hostSettings、安全配置等高价值元信息，可显著帮助攻击者做定向利用和环境画像。
- 漏洞触发数据流：
  `GET /ghost/api/admin/config` -> `mw.authAdminApi` -> `tokenPermissionCheck(config GET 放行)` -> `api.config.read` -> `publicConfig.config`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/config HTTP/1.1
Host: target
Authorization: Ghost <integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <integration-token>' \
  https://target/ghost/api/admin/config
```
- 影响：
  泄露部署环境、数据库引擎、邮件与功能开关，为后续攻击提供环境情报。
- 利用前提：
  需要 integration token。
- 现有防护：
  后台鉴权。
- 绕过/失败原因分析：
  不需要绕过，属于授权范围设计问题。

### 漏洞 2: `hostSettings/security` 暴露面需谨慎，可能泄露安全策略细节
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  `publicConfig.config` 会回传 `hostSettings` 和 `security`。是否包含对攻击者有价值的细粒度策略取决于部署内容，但从最小暴露原则看，这两个对象应谨慎评估是否需要对 integration token 开放。
- 漏洞触发数据流：
  `publicConfig.config` -> `configProperties.hostSettings/security` -> Admin API 响应
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/config HTTP/1.1
```
- 漏洞利用脚本或命令行：
```bash
curl -s -H 'Authorization: Ghost <token>' https://target/ghost/api/admin/config | jq '.config[0].hostSettings,.config[0].security'
```
- 影响：
  增加环境侦察价值。
- 利用前提：
  需要有效后台身份。
- 现有防护：
  鉴权。
- 绕过/失败原因分析：
  风险大小取决于具体配置内容。

## 5. 待验证点
- 实际返回的 `hostSettings`、`security` 是否包含可被攻击者直接利用的细节。
- 该接口是否确实需要让 integration token 调用。

## 6. 结论
该接口主要问题是信息暴露面较宽，尤其对 integration token 来说暴露了过多环境画像信息。
