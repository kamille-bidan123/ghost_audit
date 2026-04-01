# 接口审计报告

## 1. 审计入口
- 审计函数：`api.labels.destroy`
- 路由/URL：`DELETE /ghost/api/admin/labels/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L185)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | label 主键 |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 允许 `DELETE` |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L185) 注册为 `DELETE /ghost/api/admin/labels/:id`。
2. `tokenPermissionCheck` 允许 integration token 调用 `DELETE /labels/:id`。
3. 控制器 [labels.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/labels.js#L137) 调用 `models.Label.destroy({...frame.options, require: true})`。
4. `Label.destroy()` 位于 [label.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/label.js#L107)：
   - 先按 `id` 读取 label，并 eager load `members`
   - 对 `label.related('members')` 执行 `detach(null, options)`
   - 再删除 label 本身
5. 这意味着删除单个 label 会批量移除所有 member 与该 label 的关联，是一个会直接影响 newsletter 受众、segment 过滤和统计归类的高影响写操作。

## 4. 漏洞列表

### 漏洞 1: integration token 可删除标签并批量改变 member segmentation
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `DELETE /labels/:id` 对 integration token 开放，而删除实现会先 detach 所有关联 members，再删除 label。攻击者若掌握 integration token，可直接抹掉一个高价值分组，并同步移除所有会员与该标签的关系，从而影响 newsletters、links/notifications 相关统计和任何基于该标签的自动化逻辑。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/labels/:id`
  -> `mw.authAdminApi`
  -> `tokenPermissionCheck(allow labels DELETE)`
  -> `api.labels.destroy`
  -> `models.Label.destroy`
  -> `label.related('members').detach(null, options)`
  -> `label.destroy(options)`
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/labels/6645f31c9c8d3a0012345678 HTTP/1.1
Host: target
Authorization: Ghost <valid-integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/labels/6645f31c9c8d3a0012345678' \
  -X DELETE \
  -H 'Authorization: Ghost <valid-integration-token>'
```
- 影响：
  可批量改变会员分段状态，破坏依赖标签的业务流程和统计语义。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  后台鉴权；对象存在性检查。
- 修复建议：
  收缩 integration token 对 label 删除的权限，或为删除操作增加更强确认机制。

## 5. 待验证点
- 需要运行态确认 detach 大量 members 时是否会带来明显数据库放大效应；这可能形成额外的可用性问题。

## 6. 结论
这个删除接口最大的风险是“影响面很大但对 integration token 开放”。它不是传统注入漏洞，但属于高价值业务完整性入口。
