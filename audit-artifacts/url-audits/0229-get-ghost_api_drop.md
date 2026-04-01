# 接口审计报告

## 1. 审计入口
- 审计函数：`testmode router.get('/drop')`
- 路由/URL：`GET /ghost/api/drop`
- 文件位置：`ghost/core/core/server/web/api/app.js` -> `ghost/core/core/server/web/api/testmode/routes.js`
- 认证要求：无。仅在 `config.get('server:testmode') === true` 时被挂载。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 无 | 无 | 无 | 无 | 否 | 仅依赖请求本身到达 |

## 3. 数据流分析
1. 父 API 应用位于 `ghost/core/core/server/web/api/app.js`：
   - 若 `config.get('server:testmode')` 为真，执行 `apiApp.use(require('./testmode')())`
   - testmode 路由在版本重写、content/admin 子应用之前挂载
2. `ghost/core/core/server/web/api/testmode/index.js` 直接导出 `./routes`
3. `ghost/core/core/server/web/api/testmode/routes.js` 中定义：
   `router.get('/drop', () => { console.log('Request received but not responding'); });`
4. 该处理函数：
   - 不调用 `res.send` / `res.end` / `next`
   - 不抛错
   - 请求会一直保持悬挂，直到客户端断开或上游代理超时
5. 敏感操作点：
   - 占用一个活动连接
   - 若并发足够高，可耗尽连接池、worker 或反向代理上游连接数

## 4. 漏洞列表

### 漏洞 1: 无响应挂起接口导致连接耗尽型 DoS
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `/drop` 路由收到请求后完全不响应。只要 testmode 被开启，匿名攻击者即可并发建立大量挂起连接，消耗 Node.js/反向代理/负载均衡的并发连接与超时资源。
- 漏洞触发数据流：
  `GET /ghost/api/drop` -> `server:testmode` 已开启时挂载 testmode router -> `/drop` handler -> 不返回响应 -> 连接长期占用。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/drop HTTP/1.1
Host: example.com
Connection: keep-alive
```
- 漏洞利用脚本或命令行：
```bash
curl -N "https://example.com/ghost/api/drop"
```
或并发占连接：
```bash
seq 1 200 | xargs -n1 -P50 -I{} curl -Ns "https://example.com/ghost/api/drop" >/dev/null
```
- 影响：
  可导致连接池耗尽、上游超时、服务线程被长期占用，引发拒绝服务。
- 利用前提：
  必须启用 `server:testmode`，且该路径对外可访问。
- 现有防护：
  默认情况下 testmode 通常不应开启；代码中没有额外认证。
- 绕过/失败原因分析：
  一旦 testmode 暴露，此接口不需要任何绕过。

## 5. 待验证点
- 需运行态确认前置代理对该路径的 read timeout / upstream timeout 配置。
- 建议核实 testmode 是否可能在某些非开发部署中被误开启。

## 6. 结论
如果 `server:testmode` 被启用并对外暴露，这个接口本身就是一个直接的拒绝服务原语。它没有认证、没有时间上限，也没有任何响应收尾逻辑。
