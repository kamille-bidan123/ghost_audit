# 接口审计报告

## 1. 审计入口
- 审计函数：`api.config.featurebase` 路由绑定，实际目标待验证
- 路由/URL：`GET /ghost/api/admin/config/featurebase`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):25
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | 也可回落到 session |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 需要有效后台会话 |
| 请求头 | `Origin` | CORS / session 来源约束 | URL | 是 | 参与 CORS 与来源绑定 |
| 请求头 | `Host` | admin host redirect | host | 是 | 可能触发重定向 |
| 查询参数 | 任意 | `req.query` | query string | 是 | 本接口未直接消费 |

## 3. 数据流分析
1. 路由定义位于 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):25：
   `router.get('/config/featurebase', mw.authAdminApi, http(api.config.featurebase));`
2. 请求首先经过 `mw.authAdminApi`，定义见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):95。
3. `auth.authenticate.authenticateAdminApi` 由两部分组成，见 [authenticate.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/authenticate.js):6：
   - `apiKeyAuth.admin.authenticate`
   - `session.authenticate`
4. 之后进入 `auth.authorize.authorizeAdminApi`，见 [authorize.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/authorize.js):24，要求 `req.user` 或 `req.api_key` 存在。
5. 认证通过后，执行 `apiMw.updateUserLastSeen`、`apiMw.cors`、`adminSSLAndHostRedirect`、`prettyUrls`、`tokenPermissionCheck`。
6. `tokenPermissionCheck` 对 integration token 使用 allowlist，`config` 允许 `GET`，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):48-70。
7. 路由目标写成 `http(api.config.featurebase)`，但 [config.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/config.js) 仅定义了 `read`，未定义 `featurebase` 方法。
8. 同时，公开配置拼装逻辑位于 [config.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/public-config/config.js):41-46，其中 `featurebase` 只暴露：
   - `enabled`
   - `organization`
9. 基于当前静态代码，`/config/featurebase` 的真实运行行为存在不确定性：
   - 可能是框架容忍未定义并返回错误
   - 也可能运行时另有补丁/代理行为
   - 需要运行环境验证

## 4. 漏洞列表

未发现基于当前静态代码可确认的 SSRF、开放重定向、外部请求拼接或可直接利用的高危漏洞。

### 漏洞 1: 路由绑定目标疑似未定义，可能导致异常暴露或错误处理不一致
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  当前路由绑定到 `api.config.featurebase`，但 `config` endpoint 控制器中未定义该方法。如果框架对未定义 handler 的错误处理不一致，可能导致异常栈暴露、500 行为差异或监控噪音，可被用作路径探测与错误面枚举。
- 漏洞触发数据流：
  `GET /ghost/api/admin/config/featurebase` -> `mw.authAdminApi` -> `http(api.config.featurebase)` -> 目标方法解析异常或空值行为
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/config/featurebase HTTP/1.1
Host: example.com
Authorization: Ghost <valid-admin-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H 'Authorization: Ghost <valid-admin-token>' \
  https://example.com/ghost/api/admin/config/featurebase
```
- 影响：
  主要是错误面暴露、路径探测或接口稳定性问题，不构成已确认的权限突破。
- 利用前提：
  需要有效后台身份或可访问该接口的 integration token。
- 现有防护：
  管理 API 鉴权链与统一错误处理。
- 绕过/失败原因分析：
  如果框架在路由注册阶段或调用阶段统一拦截未定义 handler，则只能表现为普通错误，无法形成进一步利用。

## 5. 待验证点
- 需要在运行态确认 `http(api.config.featurebase)` 的实际行为，是返回正常数据、404、500 还是被其他层覆盖。
- 若该接口最终返回 `public-config` 中的 `featurebase` 配置，则需要确认是否确有对 integration token 暴露的业务必要性。
- 需要验证错误响应中是否泄露栈、模块名或框架内部细节。

## 6. 结论
该接口从静态代码看没有明显的外部请求、SSRF、开放重定向或输入拼接型漏洞。主要异常点是路由绑定的目标方法与 controller 定义不一致，建议在运行环境中优先验证该接口的实际行为与错误输出。
