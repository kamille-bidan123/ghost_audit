# 接口审计报告

## 1. 审计入口
- 审计函数：匿名 testmode handler
- 路由/URL：`GET /ghost/api/block/:seconds`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/testmode/routes.js):101
- 认证要求：当前代码片段未见额外鉴权

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `seconds` | URL Path | integer string | 是 | 阻塞秒数 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/testmode/routes.js):101 注册：`router.get('/block/:seconds', ...)`。
2. handler：
   - `parseInt(req.params.seconds, 10)`
   - 非法或 `<=0` 返回 400
   - 调用 `blockForSeconds(seconds)`
3. `blockForSeconds()` 在同文件 95 行附近：
   - 使用 `while (Date.now() < end) {}` busy-wait
   - 明确阻塞 Node.js event loop
4. 这不是 content API，而是 testmode 路由中的显式阻塞接口。

## 4. 漏洞列表

### 漏洞 1: 明确的事件循环阻塞型 DoS 接口
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  handler 直接基于用户输入进入 busy-wait 循环，阻塞 Node.js event loop。单次请求即可让当前进程在指定秒数内无法处理其它请求。
- 漏洞触发数据流：
  `GET /ghost/api/block/:seconds`
  -> `parseInt(req.params.seconds)`
  -> `blockForSeconds(seconds)`
  -> `while (Date.now() < end) {}`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/block/30 HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/block/30'
```
- 影响：
  直接阻塞事件循环，导致服务不可用。
- 利用前提：
  该 testmode 路由必须在当前部署中可达。
- 现有防护：
  仅检查 `seconds > 0`。
- 绕过/失败原因分析：
  没有秒数上限，也没有鉴权信息。

### 漏洞 2: 无上限秒数输入，DoS 强度可线性放大
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `seconds` 只要求为正整数，没有上限。攻击者可提交极大值造成长时间阻塞，或并发多次请求反复拖死服务。
- 漏洞触发数据流：
  large `seconds`
  -> `blockForSeconds(seconds)`
  -> long busy-wait
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/block/600 HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
seq 1 5 | xargs -I{} -n1 -P5 curl -s 'https://target/ghost/api/block/120' >/dev/null
```
- 影响：
  可造成更长时间或更高强度的拒绝服务。
- 利用前提：
  testmode 路由需要可访问。
- 现有防护：
  无秒数上限、无速率限制信息。
- 绕过/失败原因分析：
  这是显式测试后门型 DoS 面。

## 5. 待验证点
- 生产环境是否挂载了 `testmode` 路由。

## 6. 结论
这是一个明确的阻塞型 DoS 接口。如果 testmode 路由在任何非测试环境可达，应视为高优先级风险。
