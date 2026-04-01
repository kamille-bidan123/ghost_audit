# 接口审计报告

## 1. 审计入口
- 审计函数：`api.integrations.edit` 的 `keyid` 分支
- 路由/URL：`POST /ghost/api/admin/integrations/:id/api_key/:keyid/refresh`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:71`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `frame.options.id` | 字符串 | 是 | integration id |
| 路径参数 | `keyid` | `frame.options.keyid` | 字符串 | 是 | api key id |
| 查询参数 | `include` | `frame.options.include` | 字符串 | 是 | 允许 `api_keys`,`webhooks` |
| 请求头 | `Authorization` | 管理鉴权链 | `Ghost <jwt>` | 是 | token 或 session |

## 3. 数据流分析
1. 路由定义于 `routes.js:71`：`router.post('/integrations/:id/api_key/:keyid/refresh', mw.authAdminApi, http(api.integrations.edit))`。
2. endpoint `api.integrations.edit` 会把 `id/keyid/include` 作为 options 传给 `integrationsService.edit(data, options)`。
3. `IntegrationsService.edit()` 的 `keyid` 分支：
   - `ApiKeyModel.findOne({id: options.keyid})`
   - `ApiKeyModel.refreshSecret(model.toJSON(), {...options, id: options.keyid})`
   - 然后 `IntegrationModel.findOne({id: options.id}, {withRelated:['api_keys','webhooks']})`
4. `ApiKeyModel.refreshSecret()` 会生成新的 secret 并持久化。
5. 输出风险在于：刷新后的 integration 响应是否直接带回新的 key secret。

## 4. 漏洞列表

### 漏洞 1: API key 刷新接口可能在响应中返回新 secret，形成即取即用的高危凭据发放面
- 结论：可能存在
- 漏洞等级：高
- 漏洞原理：
  刷新后接口重新读取 integration，并带上 `api_keys` 关联。如果序列化层不隐藏 secret，调用方会在一次刷新请求中直接得到新的可用 admin/content key。这本身也许是产品设计，但它意味着任何能调用该接口的主体都能立即为 integration 发放新凭据。
- 漏洞触发数据流：
  `POST /integrations/:id/api_key/:keyid/refresh`
  -> `ApiKeyModel.refreshSecret(...)`
  -> `IntegrationModel.findOne(...withRelated api_keys)`
  -> 输出 integration + api_keys
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/integrations/<id>/api_key/<keyid>/refresh HTTP/1.1
Host: target
Authorization: Ghost <staff-or-admin-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s -X POST \
  -H 'Authorization: Ghost <staff-or-admin-token>' \
  https://target/ghost/api/admin/integrations/<id>/api_key/<keyid>/refresh
```
- 影响：
  可立即轮换并获取新的 integration 凭据，属于持久化控制面。
- 利用前提：
  需要后台身份。
- 现有防护：
  后台鉴权。
- 绕过/失败原因分析：
  需运行态确认返回体是否包含新 secret。

### 漏洞 2: `keyid` 与 `id` 之间当前分支未见显式归属校验
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  服务层先按 `keyid` 单独查找 API key，再刷新 secret，随后才按 `id` 读取 integration。当前分支中未见显式检查“该 keyid 是否确实属于该 integration id”。如果底层模型层也未校验，可能存在跨 integration key 刷新。
- 漏洞触发数据流：
  `options.id + options.keyid` -> `ApiKeyModel.findOne({id:keyid})` -> `refreshSecret(..., {id:keyid})` -> `IntegrationModel.findOne({id})`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/integrations/<integration-A>/api_key/<key-of-B>/refresh HTTP/1.1
Host: target
Authorization: Ghost <admin-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H 'Authorization: Ghost <admin-token>' \
  https://target/ghost/api/admin/integrations/<integration-A>/api_key/<key-of-B>/refresh
```
- 影响：
  若成立，可跨对象刷新不属于目标 integration 的 API key。
- 利用前提：
  需要可调用该接口，且知道其他 keyid。
- 现有防护：
  当前静态调用链里未见明确归属校验。
- 绕过/失败原因分析：
  很可能由模型层或权限层隐式阻断，需要运行态确认。

## 5. 待验证点
- 刷新接口响应中是否包含新 secret。
- `id` 与 `keyid` 不匹配时的真实行为。

## 6. 结论
这是一个高敏凭据操作接口，最值得优先验证的是“是否直接返回新 secret”和“是否存在跨 integration 刷新”。
