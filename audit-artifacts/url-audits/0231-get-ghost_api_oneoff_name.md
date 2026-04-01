# 接口审计报告

## 1. 审计入口
- 审计函数：`testmode router.get('/oneoff/:name')`
- 路由/URL：`GET /ghost/api/oneoff/:name`
- 文件位置：`ghost/core/core/server/web/api/app.js` -> `ghost/core/core/server/web/api/testmode/routes.js` -> `ghost/core/core/server/services/jobs/job-service.js`
- 认证要求：无。仅在 `server:testmode` 开启时挂载。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 路径参数 | `name` | URL `/oneoff/:name` | 字符串 | 是 | 直接拼接为本地 `.js` 文件路径和 job 名称 |

## 3. 数据流分析
1. `server:testmode` 为真时，`ghost/core/core/server/web/api/app.js` 会挂载 testmode router。
2. 路由位于 `ghost/core/core/server/web/api/testmode/routes.js`：
   `router.get('/oneoff/:name', (req, res) => { ... })`
3. 处理逻辑：
   - `options.solo = true`
   - `options.name = req.params.name`
   - `options.job = path.resolve(__dirname, 'jobs', `${options.name}.js`)`
   - 调用 `jobsService.addOneOffJob(options)`
   - 立即返回 `202`
4. 关键点：
   - `name` 未经过白名单、basename 或路径穿越过滤
   - `path.resolve(__dirname, 'jobs', `${name}.js`)` 会规范化路径，若 `name` 包含 `../`，可跳出 `jobs` 目录
5. `jobsService` 是 `@tryghost/job-manager` 包装器，仓库内其他位置会把绝对 JS 路径作为 `job` 传入，说明 job manager 预期会加载并执行该脚本。
6. 敏感操作点：
   - 本地文件路径构造
   - 后台 one-off job 调度
   - 可能的任意本地 JS 文件加载/执行

## 4. 漏洞列表

### 漏洞 1: 路径穿越导致任意本地 JS job 装载/执行
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  路由将用户可控的 `name` 直接拼接到 `path.resolve(__dirname, 'jobs', `${name}.js`)`。`path.resolve` 会处理 `../`，因此攻击者可把目标路径逃逸到 `jobs` 目录之外。随后该路径被交给 `jobsService.addOneOffJob` 作为 job 脚本，构成本地任意 JS 文件加载/执行面。
- 漏洞触发数据流：
  `GET /ghost/api/oneoff/:name` -> `name` 进入 `path.resolve(__dirname,'jobs',name+'.js')` -> `jobsService.addOneOffJob({solo:true,name,job:absolutePath})` -> job manager 装载/执行脚本。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/oneoff/../../../../services/members/jobs/clean-expired-comped HTTP/1.1
Host: example.com
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  "https://example.com/ghost/api/oneoff/../../../../services/members/jobs/clean-expired-comped"
```
- 影响：
  可在 testmode 环境中触发任意本地 job 脚本执行，轻则滥用后台任务，重则造成高权限本地代码执行面。
- 利用前提：
  必须启用 `server:testmode`，且目标路径上的 JS 文件存在并可被 job manager 执行。
- 现有防护：
  当前代码没有任何路径白名单或文件存在性校验。
- 绕过/失败原因分析：
  不需要绕过；`path.resolve` 自身就允许路径规范化出目录外。

### 漏洞 2: 匿名 one-off job 创建可被用于后台任务滥用
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  即使不利用路径穿越，只请求仓库内已有的 testmode job（如 `say-hello`）也会持续向 job manager 提交任务。没有认证和限速，易造成任务噪声与资源消耗。
- 漏洞触发数据流：
  `GET /ghost/api/oneoff/say-hello` -> `addOneOffJob({name:'say-hello',job:<jobs/say-hello.js>})`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/oneoff/say-hello HTTP/1.1
Host: example.com
```
- 漏洞利用脚本或命令行：
```bash
seq 1 200 | xargs -n1 -P20 -I{} curl -s "https://example.com/ghost/api/oneoff/say-hello" >/dev/null
```
- 影响：
  增加后台任务压力，污染日志，拖慢正常 job 调度。
- 利用前提：
  testmode 已启用。
- 现有防护：
  无认证、无节流。
- 绕过/失败原因分析：
  无需绕过。

## 5. 待验证点
- 需要运行态确认 job manager 对不存在文件、非 job 脚本和异常脚本的具体处理。
- 建议核实是否能借路径穿越执行仓库外可读路径上的任意 `.js` 文件。

## 6. 结论
这是 testmode 批次里风险最高的接口之一。匿名用户控制 `name` 即可构造本地 job 脚本路径，存在明确的路径穿越和潜在任意本地 JS 执行面。
