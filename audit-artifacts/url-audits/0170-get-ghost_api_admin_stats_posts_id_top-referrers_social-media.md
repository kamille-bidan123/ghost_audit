# 接口审计报告

## 1. 审计入口
- 审计函数：未在当前代码中发现对应 HTTP 路由
- 路由/URL：`GET /ghost/api/admin/stats/posts/:id/top-referrers/social-media`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js)
- 认证要求：未知，当前仓库未发现该路由注册

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | post id | 是 | 仅来自给定路由描述 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | 仅来自预期调用方式 |

## 3. 数据流分析
1. 按当前仓库代码搜索：
   - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js) 仅存在 `GET /stats/posts/:id/top-referrers`
   - [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js) 中未发现 `social-media` 专用 endpoint
   - stats services 中也未发现该子路由或独立 handler
2. 当前可见实现里，social media 归一化逻辑存在于 [referrers-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/referrers-stats-service.js):1 的 `normalizeSource()`，并被 `getReferrersForPost()` 调用。
3. 因此更可能的现状是：
   - 前端在 `top-referrers` 基础上做社交媒体分组展示
   - 或该子路由曾存在但当前分支已移除

## 4. 漏洞列表

### 漏洞 1: 当前代码中未发现该路由，存在文档/任务描述与代码不一致风险
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  安全审计依赖准确的路由映射。若任务输入中的接口与实际代码不一致，可能导致漏审、误审，或者把前端路由误当成后端接口。
- 漏洞触发数据流：
  路由描述
  -> 代码搜索未命中
  -> 无法定位 backend handler
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/posts/64f0post0123456789abcde/top-referrers/social-media HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  'https://target/ghost/api/admin/stats/posts/64f0post0123456789abcde/top-referrers/social-media'
```
- 影响：
  主要是审计准确性风险；若运行时真的存在该接口，则当前代码仓库与部署版本存在偏差。
- 利用前提：
  部署环境与当前源码不一致，或存在未纳入仓库的动态路由。
- 现有防护：
  无。
- 绕过/失败原因分析：
  这是代码与接口清单不一致问题，不是直接可利用漏洞。

## 5. 待验证点
- 运行时部署是否存在额外代理层、插件或历史版本接口。
- 前端是否把 `top-referrers` 的返回结果再做社交媒体分组，而不是由后端提供独立路由。

## 6. 结论
当前代码仓库中未发现 `GET /ghost/api/admin/stats/posts/:id/top-referrers/social-media` 的后端实现。更合理的推断是它并非独立 API，而是前端基于 `top-referrers` 结果做的视图分组，或该接口存在于其他版本/部署层。
