# 接口审计报告

## 1. 审计入口
- 审计函数：`testmode router.get('/job/:timeout')`
- 路由/URL：`GET /ghost/api/job/:timeout`
- 文件位置：`ghost/core/core/server/web/api/app.js` -> `ghost/core/core/server/web/api/testmode/routes.js` -> `ghost/core/core/server/services/jobs/job-service.js`
- 认证要求：无。仅在 `server:testmode` 开启时挂载。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 路径参数 | `timeout` | URL `/job/:timeout` | 数值字符串 | 是 | 直接乘以 `1000` 作为延时毫秒数 |

## 3. 数据流分析
1. `ghost/core/core/server/web/api/app.js` 仅在 `config.get('server:testmode')` 为真时挂载 testmode router。
2. 路由位于 `ghost/core/core/server/web/api/testmode/routes.js`：
   `router.get('/job/:timeout', (req, res) => { ... })`
3. 处理逻辑：
   - 若没有 `req.params.timeout`，直接返回 `200`
   - 否则执行 `const timeout = req.params.timeout * 1000`
   - 构造一个内联 job：`setTimeout(resolve, timeout)`
   - 调用 `jobsService.addJob({job: <function>, offloaded: false})`
   - 立即返回 `202`
4. `jobsService` 位于 `ghost/core/core/server/services/jobs/job-service.js`：
   - 是 `@tryghost/job-manager` 的包装器
   - 暴露 `inlineQueue`、`bree` 等任务执行能力
5. 敏感操作点：
   - 将完全匿名、完全可控的 `timeout` 转换为队列 job
   - 每次请求都会创建一个新的待执行任务
   - 没有频控、上限或参数校验

## 4. 漏洞列表

### 漏洞 1: 无认证任务排队接口可被用于队列膨胀和资源耗尽
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口对匿名请求开放，并把用户控制的 `timeout` 直接转换成后台 job。攻击者可以高并发提交大量长时间 job，撑爆 inline queue、延迟正常任务，或导致进程长期维持大量定时器。
- 漏洞触发数据流：
  `GET /ghost/api/job/:timeout` -> testmode handler -> `jobsService.addJob({job: () => setTimeout(resolve, timeout), offloaded:false})` -> inline queue / job manager 持续积压。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/job/3600 HTTP/1.1
Host: example.com
```
- 漏洞利用脚本或命令行：
```bash
curl -i "https://example.com/ghost/api/job/3600"
```
并发堆积：
```bash
seq 1 500 | xargs -n1 -P50 -I{} curl -s "https://example.com/ghost/api/job/3600" >/dev/null
```
- 影响：
  队列拥塞、调度延迟、内存和定时器资源消耗增加，影响正常后台任务。
- 利用前提：
  必须启用 `server:testmode`，且接口可被访问。
- 现有防护：
  代码内未看到认证、限速或 timeout 上限。
- 绕过/失败原因分析：
  无需绕过；接口天然可滥用。

### 漏洞 2: `timeout` 未校验，异常值可能导致不可预测调度行为
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  `timeout` 直接参与数值乘法，没有 `parseInt`、边界检查或 `NaN` 处理。传入极大值、负值或非数字字符串时，最终行为依赖 JavaScript 数值转换与 `setTimeout` 实现，可能产生立即执行、超长延时或异常调度。
- 漏洞触发数据流：
  `req.params.timeout` -> `timeout = req.params.timeout * 1000` -> `setTimeout(..., timeout)`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/job/-1 HTTP/1.1
Host: example.com
```
或
```http
GET /ghost/api/job/9999999999 HTTP/1.1
Host: example.com
```
- 漏洞利用脚本或命令行：
```bash
curl -i "https://example.com/ghost/api/job/-1"
curl -i "https://example.com/ghost/api/job/9999999999"
```
- 影响：
  可能造成异常任务行为、测试环境不稳定或额外资源占用。
- 利用前提：
  testmode 已启用。
- 现有防护：
  无参数校验。
- 绕过/失败原因分析：
  需要运行态验证具体 Node.js 对异常 timeout 的处理方式。

## 5. 待验证点
- 建议运行态验证 queue 长度、并发策略和异常 timeout 的真实行为。
- 应继续检查 `@tryghost/job-manager` 对过量 inline job 是否有内部上限。

## 6. 结论
该接口在 testmode 暴露时是明显的任务队列滥用入口。匿名用户可直接制造大量长耗时后台任务，且 `timeout` 缺乏最基本的边界校验。
