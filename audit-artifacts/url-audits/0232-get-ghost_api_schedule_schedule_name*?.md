# 接口审计报告

## 1. 审计入口
- 审计函数：`testmode router.get('/schedule/:schedule/:name*?')`
- 路由/URL：`GET /ghost/api/schedule/:schedule/:name*?`
- 文件位置：`ghost/core/core/server/web/api/app.js` -> `ghost/core/core/server/web/api/testmode/routes.js` -> `ghost/core/core/server/services/jobs/job-service.js`
- 认证要求：无。仅在 `server:testmode` 开启时挂载。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 路径参数 | `schedule` | URL `/schedule/:schedule/...` | 字符串 | 是 | 直接传给 `addJob({at: schedule})` |
| 路径参数 | `name` | URL `/schedule/:schedule/:name*?` | 字符串，可含路径片段 | 是 | 直接参与 job 名和本地文件路径构造 |

## 3. 数据流分析
1. `server:testmode` 打开时，父 API 应用在 `ghost/core/core/server/web/api/app.js` 中无认证挂载 testmode router。
2. 路由位于 `ghost/core/core/server/web/api/testmode/routes.js`：
   `router.get('/schedule/:schedule/:name*?', (req, res) => { ... })`
3. 处理逻辑：
   - 若缺少 `schedule`，返回 400
   - `const schedule = req.params.schedule`
   - `const jobName = req.params.name || \`generic-\${Date.now()}\``
   - 若存在 `name`：
     - `const jobPath = path.resolve(__dirname, 'jobs', `${req.params.name}.js`)`
     - `jobsService.addJob({at: schedule, job: jobPath, name: jobName})`
   - 若不存在 `name`：
     - `jobsService.addJob({at: schedule, job: () => setTimeout(resolve, 20000), name: jobName})`
   - 返回 `202`
4. 关键点：
   - `schedule` 未做格式验证，完全交给 job manager 解析
   - `name` 带 `*?`，可包含多段路径，更利于目录穿越
   - 若不给 `name`，仍能创建一个默认 20 秒的计划任务
5. 敏感操作点：
   - 可控调度时间表达式
   - 可控本地 job 脚本路径
   - 后台长期定时任务注册

## 4. 漏洞列表

### 漏洞 1: 路径穿越导致可调度任意本地 JS job
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `name` 会被直接拼进 `path.resolve(__dirname, 'jobs', `${req.params.name}.js`)`，而该路由的 `:name*?` 允许包含多级路径。攻击者可借 `../` 跳出 `jobs` 目录，把任意本地 JS 文件注册为计划任务。
- 漏洞触发数据流：
  `GET /ghost/api/schedule/:schedule/:name*?` -> `name` 进入 `path.resolve(...)` -> `jobsService.addJob({at:schedule,job:absolutePath,name})` -> job manager 调度执行。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/schedule/5s/../../../../services/outbox/jobs/outbox-job HTTP/1.1
Host: example.com
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  "https://example.com/ghost/api/schedule/5s/../../../../services/outbox/jobs/outbox-job"
```
- 影响：
  匿名攻击者可在 testmode 环境中注册任意本地 JS 脚本为定时任务，形成高危本地代码执行/滥用面。
- 利用前提：
  testmode 已启用，且目标 JS 文件存在并可由 job manager 执行。
- 现有防护：
  无路径校验、无白名单。
- 绕过/失败原因分析：
  无需绕过，代码路径直接成立。

### 漏洞 2: 无认证可注册无限计划任务，导致调度器膨胀
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  即使不给 `name`，接口也会创建一个匿名计划任务，job 内容是 20 秒后 resolve 的函数。攻击者可反复请求，向调度器注册大量计划任务，影响 `bree` worker/interval 管理和系统稳定性。
- 漏洞触发数据流：
  `GET /ghost/api/schedule/:schedule` -> `jobsService.addJob({at:schedule, job:<20s function>, name:generic-*})`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/schedule/5s HTTP/1.1
Host: example.com
```
- 漏洞利用脚本或命令行：
```bash
seq 1 200 | xargs -n1 -P20 -I{} curl -s "https://example.com/ghost/api/schedule/5s" >/dev/null
```
- 影响：
  计划任务数量暴涨，后台调度器和日志系统承压，可能拖慢正常作业。
- 利用前提：
  testmode 已启用。
- 现有防护：
  无认证、无节流、无配额。
- 绕过/失败原因分析：
  无需绕过。

### 漏洞 3: `schedule` 未校验，异常表达式可能触发不可预测调度行为
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  `schedule` 被原样传入 `addJob({at:schedule})`，没有语法验证、白名单或长度限制。异常 cron/interval 表达式的行为依赖下游 job manager，可能造成高频调度或错误堆积。
- 漏洞触发数据流：
  `req.params.schedule` -> `jobsService.addJob({at:schedule,...})`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/schedule/* * * * */say-hello HTTP/1.1
Host: example.com
```
- 漏洞利用脚本或命令行：
```bash
curl -i "https://example.com/ghost/api/schedule/1s/say-hello"
```
- 影响：
  可能触发高频执行、错误日志爆炸和资源消耗。
- 利用前提：
  testmode 已启用。
- 现有防护：
  无显式校验。
- 绕过/失败原因分析：
  具体高频调度语法需结合 `@tryghost/job-manager`/Bree 运行态确认。

## 5. 待验证点
- 建议运行态验证 `schedule` 支持的表达式类型和最小粒度。
- 需要确认 job manager 对重复 `name`、重复 `at` 的覆盖还是并存策略。

## 6. 结论
该接口同时具备“匿名创建计划任务”和“路径穿越指定 job 脚本”两类高危特征。只要 testmode 被启用并暴露到外部，就足以构成显著的后台任务滥用面。
