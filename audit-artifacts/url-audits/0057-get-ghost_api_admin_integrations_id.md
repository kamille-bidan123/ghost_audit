# 接口审计报告

## 1. 审计入口
- 审计函数：`api.integrations.read`
- 路由/URL：`GET /ghost/api/admin/integrations/:id`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:69`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `frame.data.id` | 字符串 | 是 | 目标 integration |
| 查询参数 | `include` | `frame.options.include` | 字符串 | 是 | 允许 `api_keys`,`webhooks` |
| 请求头 | `Authorization` | 管理鉴权链 | `Ghost <jwt>` | 是 | token 或 session |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由定义于 `routes.js:69`：`router.get('/integrations/:id', mw.authAdminApi, http(api.integrations.read))`。
2. `mw.authAdminApi` 拦住 integration token，但 staff/admin token 与 session 可继续。
3. endpoint 见 `integrations.js`：
   - `data: ['id']`
   - `options: ['include']`
   - `include` 白名单为 `api_keys`,`webhooks`
   - 最终调用 `models.Integration.findOne(data, Object.assign(options, {require:true}))`
4. 输出敏感度取决于 integration 序列化是否包含 API key secret 或 webhook secret。
5. `api-key` 模型持久化的是 `secret`，输出 mapper 中可见会把 key 序列化为 `${id}:${secret}` 形式，见 `ghost/core/core/server/api/endpoints/utils/serializers/output/mappers/integrations.js`。

## 4. 漏洞列表

### 漏洞 1: `include=api_keys` 可能直接暴露可用 API key 凭据
- 结论：可能存在
- 漏洞等级：高
- 漏洞原理：
  代码中存在 integrations 输出 mapper，会把每个 key 的 `secret` 转成 `${id}:${secret}`。这与 Ghost 常见 API key 表达形式一致，意味着读取 integration 详情时如果包含 `api_keys`，返回值可能就是可直接使用的 content/admin key。
- 漏洞触发数据流：
  `GET /ghost/api/admin/integrations/:id?include=api_keys` -> `api.integrations.read` -> `models.Integration.findOne(...withRelated api_keys)` -> 输出 mapper 将 `secret` 转为 `${id}:${secret}` -> 响应返回
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/integrations/<id>?include=api_keys HTTP/1.1
Host: target
Authorization: Ghost <staff-token-or-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -sG \
  -H 'Authorization: Ghost <staff-token>' \
  --data-urlencode 'include=api_keys' \
  https://target/ghost/api/admin/integrations/<id>
```
- 影响：
  若返回的是可直接使用的 key，则拥有读取权限的后台主体可立即获得新的 API 访问凭据。
- 利用前提：
  需要后台身份。
- 现有防护：
  `include` 值白名单；integration token 无法访问。
- 绕过/失败原因分析：
  需运行态确认响应是否真的暴露完整 key。

## 5. 待验证点
- 实际响应中 `api_keys.secret` 是否存在以及是否可直接用于认证。
- staff token 是否允许读取 integration 详情。

## 6. 结论
这是一个高价值信息暴露面，重点不在输入，而在返回值是否包含可直接使用的 API key。
