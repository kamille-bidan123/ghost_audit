# 接口审计报告

## 1. 审计入口
- 审计函数：`api.integrations.destroy`
- 路由/URL：`DELETE /ghost/api/admin/integrations/:id`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:73`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `frame.options.id` | 字符串 | 是 | 目标 integration 主键 |
| 请求头 | `Authorization` | 管理鉴权链 | `Ghost <jwt>` | 是 | token 或 session |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由定义于 `routes.js:73`：`router.del('/integrations/:id', mw.authAdminApi, http(api.integrations.destroy))`。
2. `mw.authAdminApi` 不允许 integration token 访问 `integrations` 资源，因此主要由后台用户/staff token 调用。
3. endpoint 见 `ghost/core/core/server/api/endpoints/integrations.js`：
   - 校验 `options.id` 必填
   - 调用 `models.Integration.destroy({id, require:true})`
4. `Integration` 模型默认会带上 `api_keys` 关联，且关系 `api_keys`/`webhooks` 标记为可编辑，见 `ghost/core/core/server/models/integration.js`。
5. 该接口属于高影响运维操作，可直接移除一个 integration 及其关联能力。

## 4. 漏洞列表

### 漏洞 1: 高敏删除能力对 staff token 暴露面需谨慎
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  路由层对 staff token 未做特殊阻断，仅阻断了 `/db` 全删与 `/users/owner`。如果较低权限 staff token 能调用 integration 删除接口，则可通过销毁集成来中断业务或清除审计通道。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/integrations/:id` -> `mw.authAdminApi` -> `tokenPermissionCheck(staff token 分支放行)` -> `api.integrations.destroy` -> `models.Integration.destroy`
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/integrations/<id> HTTP/1.1
Host: target
Authorization: Ghost <staff-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X DELETE \
  -H 'Authorization: Ghost <staff-token>' \
  https://target/ghost/api/admin/integrations/<id>
```
- 影响：
  可导致集成与相关自动化链路中断。
- 利用前提：
  需要有效 staff/admin 身份。
- 现有防护：
  后台鉴权与模型权限系统。
- 绕过/失败原因分析：
  是否成立取决于 endpoint 级权限配置对 staff 角色的实际限制。

## 5. 待验证点
- staff token 实际是否可删 integration。
- 删除 integration 是否级联删除其 API key / webhook，以及审计行为是否足够明确。

## 6. 结论
该接口本身没有典型输入型漏洞，风险核心在于高敏破坏性能力的角色边界。
