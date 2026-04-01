# 接口审计报告

## 1. 审计入口
- 审计函数：匿名处理函数 `router.get('/400', (req, res) => res.sendStatus(400))`
- 路由/URL：`GET /ghost/api/400`
- 文件位置：
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/app.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/testmode/routes.js`
- 认证要求：无认证，但仅在 `config.get('server:testmode')` 为真时挂载

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| HTTP 请求路径 | 无 | URL path | 固定路径 | 否 | 仅命中测试路由 |
| HTTP 请求头 | 通用请求头 | Express `req.headers` | 字符串 | 是 | 处理函数未使用 |

## 3. 数据流分析
1. 请求进入 `/ghost/api/*` 父应用，定义在 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/app.js`。
2. 只有当 `config.get('server:testmode')` 为真时，`apiApp.use(require('./testmode')());` 才会挂载 testmode 路由。
3. `testRoutes()` 在 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/testmode/routes.js` 中定义，`router.get('/400', (req, res) => res.sendStatus(400));` 直接返回 HTTP 400。
4. 该接口没有认证、授权、参数解析、数据库访问、文件系统访问、外部请求、模板渲染或重定向。
5. 这是一个纯测试/故障注入端点，敏感点不在数据流，而在“是否被误暴露到非测试环境”。

## 4. 漏洞列表

### 漏洞 1: 测试模式路由误暴露
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：该接口本身不处理用户数据，但如果生产环境误开启 `server:testmode`，则会向匿名用户暴露一组故障注入与调试路由，形成环境指纹泄露和潜在运维面暴露。
- 漏洞触发数据流：`config.get('server:testmode') == true -> apiApp.use(require('./testmode')()) -> 匿名访问 /ghost/api/400`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/400 HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -i https://target/ghost/api/400
```
- 影响：泄露测试模式开启状态；通常与同组 `/slow`、`/job`、`/block`、`/drop` 路由一起扩大风险。
- 利用前提：服务端启用了 `server:testmode`。
- 现有防护：仅通过配置开关挂载，不默认暴露。
- 绕过/失败原因分析：如果生产环境未启用 testmode，则该路由不存在。

## 5. 待验证点
- 目标部署是否可能在非测试环境启用 `server:testmode`。
- 同组 testmode 端点是否被网络层、网关或 ACL 单独阻断。

## 6. 结论
该接口本身没有输入处理和可利用数据流，核心风险完全取决于 testmode 是否被误开。若只在测试环境可达，则风险较低；若生产暴露，则应视为错误配置告警信号。
