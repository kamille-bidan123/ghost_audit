# 接口审计报告

## 1. 审计入口
- 审计函数：`api.publicSettings.browse`
- 路由/URL：`GET /ghost/api/content/settings`
- 文件位置：`ghost/core/core/server/web/api/endpoints/content/routes.js:37`
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `key` | Content API key | string | 是 | 通过 `?key=` |
| 请求头 | `Authorization` | GhostMembers token | `GhostMembers <jwt>` | 是 | member token |
| 请求头 | `Origin` | CORS | URL | 是 | 参与跨域判断 |

## 3. 数据流分析
1. 路由定义于 `content/routes.js:37`：`router.get('/settings', mw.authenticatePublic, http(api.publicSettings.browse))`。
2. `mw.authenticatePublic` 依次执行：
   - `shared.middleware.brute.contentApiKey`
   - `auth.authenticate.authenticateContentApi`
   - `auth.authorize.authorizeContentApi`
   - `cors()`
   - `adminSSLAndHostRedirect`
   - `prettyUrls`
3. endpoint 见 `settings-public.js`：
   - 返回 `settingsCache.getPublic()`
   - 附加 `url`, `version`, `labs`
4. 该接口是公开内容 API 的配置读取面，风险核心是“公开范围是否过宽”，不是写操作。

## 4. 漏洞列表

### 漏洞 1: 内容 API key 通过查询参数传递，存在泄露面
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  该接口常通过 `?key=` 方式使用内容 API key。查询参数型凭据容易出现在日志、浏览器历史、代理、Referrer 或监控系统中，增加泄露概率。
- 漏洞触发数据流：
  `GET /ghost/api/content/settings?key=...` -> `authenticateContentApiKey(req.query.key)` -> 成功后返回公开设置
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/settings?key=<content-api-key> HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/settings?key=<content-api-key>'
```
- 影响：
  增加内容 API key 的暴露面。
- 利用前提：
  需要知道 content API key。
- 现有防护：
  key 类型校验和爆破限制。
- 绕过/失败原因分析：
  不是绕过问题，是凭据承载方式先天较弱。

## 5. 待验证点
- `settingsCache.getPublic()` 的公开字段范围是否符合最小暴露原则。

## 6. 结论
该接口本身是预期的公开读取面，没有明显高危漏洞；主要问题是内容 API key 查询参数的泄露面。
