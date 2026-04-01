# 接口审计报告

## 1. 审计入口
- 审计函数：匿名处理函数 `router.get('/404', (req, res) => res.sendStatus(404))`
- 路由/URL：`GET /ghost/api/404`
- 文件位置：
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/app.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/testmode/routes.js`
- 认证要求：无认证，但仅在 `server:testmode` 开启时存在

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| HTTP 请求路径 | 无 | URL path | 固定路径 | 否 | 固定测试路径 |
| HTTP 请求头 | 通用请求头 | Express `req.headers` | 字符串 | 是 | 未被使用 |

## 3. 数据流分析
1. 请求首先进入 `/ghost/api/*`，父应用位于 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/app.js`。
2. 仅在 `config.get('server:testmode')` 为真时，testmode 路由被挂载。
3. `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/testmode/routes.js` 中，`router.get('/404', (req, res) => res.sendStatus(404));` 直接返回状态码。
4. 无认证、无授权、无参数解析、无 DB、无 FS、无外联、无模板。
5. 实际风险依赖部署配置，而不是代码执行链。

## 4. 漏洞列表

### 漏洞 1: 测试模式路由误暴露
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：若生产启用 testmode，匿名用户可探测到调试路由存在，从而确认系统运行在非预期模式，并进一步尝试同组更危险的测试接口。
- 漏洞触发数据流：`server:testmode -> testmode router -> /404`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/404 HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -i https://target/ghost/api/404
```
- 影响：环境指纹泄露；与其他 testmode 路由联动时风险上升。
- 利用前提：部署配置错误，testmode 暴露。
- 现有防护：仅在 testmode 下挂载。
- 绕过/失败原因分析：未开启 testmode 时不可达。

## 5. 待验证点
- 生产环境是否存在开启 testmode 的场景。
- 网关是否会统一拦截 `/ghost/api/{400,404,500,...}` 这些测试路由。

## 6. 结论
该接口本身没有用户可控数据流，也不存在直接注入类问题。它的唯一实际风险是测试功能被错误暴露到非测试环境。
