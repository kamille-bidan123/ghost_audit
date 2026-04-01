# 接口审计报告

## 1. 审计入口
- 审计函数：`api.mentions.receive` -> `MentionController.receive`
- 路由/URL：`POST /webmentions/receive`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/webmentions/routes.js#L21)
- 认证要求：匿名可访问，受 `webmentionsLimiter`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Body | `source` | URL-encoded Body | URL string | 是 | 外部来源页面 |
| Body | `target` | URL-encoded Body | URL string | 是 | 目标站内 URL |
| Body | 其他表单字段 | URL-encoded Body | 任意键值 | 是 | 作为 payload 落入日志/处理链 |
| 网络层 | `req.ip` | 连接信息 | IP | 条件可控 | 限速键 |

## 3. 数据流分析
1. 路由在 [webmentions/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/webmentions/routes.js#L21) 注册为 `POST /webmentions/receive`。
2. 入口中间件：
   - `cacheControl('private')`
   - `webmentionsLimiter`
   - `bodyParser.urlencoded({extended:true, limit:'5mb'})`
3. endpoint [mentions.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/mentions.js#L23) 将其定义为匿名 `permissions:false`，成功返回 `202`。
4. `MentionController.receive()` 位于 [mention-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/mentions/mention-controller.js#L123)：
   - 先 `logging.info('[Webmention] ' + JSON.stringify(frame.data))`
   - 然后异步入队 `processWebmention`
   - 取 `source/target/...payload`
   - 对 `source` 与 `target` 执行 `new URL(...)`
   - 调 `mentionsApi.processWebmention(...)`
5. `MentionsAPI.processWebmention()` 会根据 `source/target` 查现有 mention，再进入更新链，见 [mentions-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/mentions/mentions-api.js#L270)；后续会触发对 source 页面抓取、target 路由匹配和 metadata 提取。

## 4. 漏洞列表

### 漏洞 1: 匿名接口可驱动异步外联抓取，形成 SSRF/资源消耗入口
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  该接口对匿名开放，并把用户提供的 `source` 交给后续 mention 处理链。虽然项目其他地方对外联请求已有 SSRF 防护设计，但从数据流上看，这里依然是一个可持续驱动服务端抓取外部 URL 的匿名入口，风险取决于 mentions 链路里的 URL 校验与请求库防护是否完备。
- 漏洞触发数据流：
  `POST /webmentions/receive`
  -> `webmentionsLimiter`
  -> `MentionController.receive`
  -> `processWebmention`
  -> `new URL(source)`
  -> `MentionsAPI.processWebmention`
  -> 后续抓取 source/metadata
- 漏洞触发 URL 参数构造：
```http
POST /webmentions/receive HTTP/1.1
Host: target
Content-Type: application/x-www-form-urlencoded

source=https%3A%2F%2Fattacker.example%2Fmention&target=https%3A%2F%2Ftarget.example%2Fp%2Fpost
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/webmentions/receive' \
  -X POST \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data 'source=https://attacker.example/mention&target=https://target.example/p/post'
```
- 影响：
  可驱动服务端发起外联请求，若 SSRF 防护出现边界缺陷，可能进一步探测内网或消耗资源。
- 利用前提：
  匿名即可访问。
- 现有防护：
  `webmentionsLimiter`；异步队列；后续 mentions/request-external 防护链。
- 修复建议：
  对 `source` 做更严格的协议、host 和私网校验，并保留低资源预算。

### 漏洞 2: 请求体上限较大且完整记录到日志，存在日志放大/污染面
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  接口允许最多 `5mb` 的 URL-encoded body，并在 `MentionController.receive()` 里直接 `JSON.stringify(frame.data)` 写日志。攻击者可以发送超大或畸形 payload，放大日志量并污染日志内容。
- 漏洞触发数据流：
  `POST /webmentions/receive`
  -> `bodyParser.urlencoded({limit:'5mb'})`
  -> `MentionController.receive`
  -> `logging.info(JSON.stringify(frame.data))`
- 漏洞触发 URL 参数构造：
```http
POST /webmentions/receive HTTP/1.1
Host: target
Content-Type: application/x-www-form-urlencoded

source=https%3A%2F%2Fattacker.example%2F&target=https%3A%2F%2Ftarget.example%2F&a=<very-large-data>
```
- 漏洞利用脚本或命令行：
```bash
python3 - <<'PY'
import urllib.parse
payload = {
  "source": "https://attacker.example/",
  "target": "https://target.example/p/post",
  "a": "A" * 2000000
}
print(urllib.parse.urlencode(payload))
PY
```
- 影响：
  增加日志写入压力并降低日志可读性，可能影响告警和取证。
- 利用前提：
  匿名即可访问。
- 现有防护：
  `5mb` body 上限；限速。
- 修复建议：
  避免完整记录未筛选的 `frame.data`，仅记录 `source/target` 摘要并限制字段长度。

## 5. 待验证点
- 需要对 mentions 后续抓取链做专门 SSRF 对抗测试，尤其是 DNS rebinding、IPv6 与重定向边界。

## 6. 结论
`/webmentions/receive` 是匿名外联驱动入口，风险集中在 SSRF 边界和资源消耗，而不是直接的同步响应漏洞。
