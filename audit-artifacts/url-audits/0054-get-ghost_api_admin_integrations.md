# 接口审计报告

## 1. 审计入口
- 审计函数：`api.integrations.browse`
- 路由/URL：`GET /ghost/api/admin/integrations`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:68`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `include` | `frame.options.include` | 字符串 | 是 | 允许 `api_keys`,`webhooks` |
| 查询参数 | `limit` | `frame.options.limit` | 整数 | 是 | 分页 |
| 请求头 | `Authorization` | 管理鉴权链 | `Ghost <jwt>` | 是 | token 或 session |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由定义于 `routes.js:68`：`router.get('/integrations', mw.authAdminApi, http(api.integrations.browse))`。
2. `mw.authAdminApi` 不允许 integration token 访问 `integrations`，因此主要由后台用户和 staff token 使用。
3. endpoint 见 `ghost/core/core/server/api/endpoints/integrations.js`：
   - 允许 `include` 取值为 `api_keys`、`webhooks`
   - 直接调用 `models.Integration.findPage(options)`
4. 如果请求带 `include=api_keys`，则返回集成及其 API key 关联对象；若序列化包含 key secret，则风险极高，需要运行态确认。

## 4. 漏洞列表

### 漏洞 1: `include=api_keys` 可能扩大敏感集成信息暴露面
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  该接口显式允许 `include=api_keys`。若序列化层把 API key 的敏感属性返回给调用方，则拥有后台只读能力的主体可枚举所有集成及其 key 信息。静态代码未直接显示输出裁剪，因此需运行态验证。
- 漏洞触发数据流：
  `GET /ghost/api/admin/integrations?include=api_keys` -> `api.integrations.browse` -> `models.Integration.findPage(options)` -> 序列化返回
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/integrations?include=api_keys HTTP/1.1
Host: target
Authorization: Ghost <staff-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -sG \
  -H 'Authorization: Ghost <staff-token>' \
  --data-urlencode 'include=api_keys' \
  https://target/ghost/api/admin/integrations
```
- 影响：
  若返回敏感 key 属性，将显著扩大供应链与集成侧风险。
- 利用前提：
  需要后台身份。
- 现有防护：
  `include` 值白名单。
- 绕过/失败原因分析：
  是否高危取决于输出序列化是否隐藏 secret。

## 5. 待验证点
- `include=api_keys` 返回体是否包含 `secret`、`admin/content` key 明文或可恢复信息。
- staff token 是否允许访问该接口。

## 6. 结论
该接口主要是集成元数据读取面，核心风险在于 `include=api_keys` 的真实输出敏感度，需要运行态确认。
