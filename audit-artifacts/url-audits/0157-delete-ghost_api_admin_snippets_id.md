# 接口审计报告

## 1. 审计入口
- 审计函数：`api.snippets.destroy`
- 路由/URL：`DELETE /ghost/api/admin/snippets/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L370)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | snippet 主键 |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L370) 注册为 `DELETE /ghost/api/admin/snippets/:id`。
2. integration token 不允许访问 `snippets` 实体。
3. 控制器 [snippets.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/snippets.js#L110) 要求 `options.id`，随后执行 `models.Snippet.destroy({...frame.options, require: true})`。

## 4. 漏洞列表

### 漏洞 1: 未发现可确认的高可信可利用漏洞
- 结论：未发现
- 漏洞等级：无
- 漏洞原理：
  删除接口仅接受主键输入，且 integration token 无法访问。当前静态代码未见直接可利用问题。
- 漏洞触发数据流：
  不适用。
- 漏洞触发 URL 参数构造：
  不适用。
- 漏洞利用脚本或命令行：
  不适用。
- 影响：
  当前静态审计下未发现可直接利用的安全缺陷。
- 现有防护：
  `mw.authAdminApi`、integration token 拒绝、对象存在性检查。

## 5. 待验证点
- 需要确认 snippet 删除是否会影响任何缓存或已嵌入页面的引用一致性。

## 6. 结论
这个删除接口当前没有表现出明确漏洞。
