# 接口审计报告

## 1. 审计入口
- 审计函数：`api.labels.read`
- 路由/URL：`GET /ghost/api/admin/labels/slug/:slug`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L182)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `slug` | `req.params.slug` | string | 是 | label slug |
| 查询参数 | `include` | `req.query.include` | string | 是 | 仅允许 `count.members` |
| 查询参数 | `filter` | `req.query.filter` | string | 是 | 附加过滤 |
| 查询参数 | `fields` | `req.query.fields` | CSV/string | 是 | 返回列筛选 |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 允许 `GET` |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L182) 注册为 `GET /ghost/api/admin/labels/slug/:slug`，仍由 `api.labels.read` 处理。
2. 控制器 [labels.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/labels.js#L41) 允许 `data: ['id','slug']`，因此这里的路径参数 `slug` 会进入 `models.Label.findOne(frame.data, frame.options)`。
3. `tokenPermissionCheck` 同样允许 integration token 读取。
4. 如果请求 `include=count.members`，则模型层会返回标签对应 member 数量。

## 4. 漏洞列表

### 漏洞 1: integration token 可按 slug 精准枚举标签分段
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  与按 `id` 读取相比，按 `slug` 检索更适合自动化爆破和业务语义猜测。泄露的 integration token 可以直接测试诸如 `vip`、`churn-risk`、`newsletter-a` 等 slug 是否存在，并读取对应 member 计数，帮助攻击者理解站点分群策略。
- 漏洞触发数据流：
  `GET /ghost/api/admin/labels/slug/:slug`
  -> `mw.authAdminApi`
  -> `tokenPermissionCheck(allow labels GET)`
  -> `api.labels.read`
  -> `models.Label.findOne({slug})`
  -> 可选 `countRelations.members`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/labels/slug/vip?include=count.members HTTP/1.1
Host: target
Authorization: Ghost <valid-integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <valid-integration-token>' \
  'https://target/ghost/api/admin/labels/slug/vip?include=count.members'
```
- 影响：
  降低对方对会员分组和 newsletter targeting 体系的保密性。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  后台鉴权；`include` 白名单。
- 修复建议：
  如果 integration token 无需感知标签体系，可缩小该读取面。

## 5. 待验证点
- 需要确认是否存在高价值 label slug 命名规范可被系统性猜测；若存在，按 slug 读取的情报价值会明显高于按 id 读取。

## 6. 结论
这个接口没有直接注入问题，但它进一步放大了 integration token 对标签体系的可枚举性。
