# 接口审计报告

## 1. 审计入口
- 审计函数：`api.recommendations.browse`
- 路由/URL：`GET /ghost/api/admin/recommendations`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):386
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | 后台 token |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 查询参数 | `limit` | `frame.options.limit` | 整数 | 是 | 默认 `5` |
| 查询参数 | `page` | `frame.options.page` | 整数 | 是 | 默认 `1` |
| 查询参数 | `filter` | `frame.options.filter` | 字符串 | 是 | 进入 repository 查询 |
| 查询参数 | `order` | `frame.options.order` | 字符串 | 是 | 经过 enum 映射 |
| 查询参数 | `include` | `frame.options.withRelated` | 数组 | 是 | 仅允许计数字段映射 |

## 3. 数据流分析
1. 路由定义位于 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):386：
   `router.get('/recommendations', mw.authAdminApi, http(api.recommendations.browse));`
2. 请求先经过 `mw.authAdminApi`，包括 admin 身份认证、授权、CORS、host redirect、pretty URL 与 token allowlist 检查，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):95。
3. endpoint 控制器位于 [recommendations.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/recommendations.js):18，调用 `recommendations.controller.browse(frame)`。
4. `RecommendationController.browse` 位于 [recommendation-controller.ts](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/recommendations/service/recommendation-controller.ts):136：
   - `page`、`limit` 用 `UnsafeData` 取整数
   - `include` 通过 `RecommendationIncludesMap` 做白名单映射
   - `order` 通过 `RecommendationOrderMap` + enum 校验后映射
   - `filter` 原样取为字符串
5. 然后调用：
   - `service.countRecommendations({})`
   - `service.listRecommendations({page, limit, filter, include, order})`
6. `RecommendationService.listRecommendations` 位于 [recommendation-service.ts](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/recommendations/service/recommendation-service.ts):233，最终进入 repository 的 `getAll/getPage`。
7. 在本接口的请求路径中，没有调用 `recommendationMetadataService.fetch()`、`oembedService`、`externalRequest` 或 webmention 发送逻辑。
8. 因此该接口属于“后台读取 recommendation 数据”，不是“即时外联抓取”接口。

## 4. 漏洞列表

### 漏洞 1: `filter` 查询语义可控，存在 repository/NQL 查询边界风险
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  控制器对 `order` 和 `include` 做了白名单收敛，但 `filter` 仅作为普通字符串传入 service/repository 查询层。若底层过滤语法处理存在缺陷，可能造成：
  - 高复杂度查询
  - 过滤语义越界
  - 查询层异常
  目前未见直接 SQL 拼接证据，因此定为待验证而非确认注入。
- 漏洞触发数据流：
  `GET /ghost/api/admin/recommendations?filter=...` -> `RecommendationController.browse()` -> `RecommendationService.listRecommendations({filter})` -> repository `getPage/getAll`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/recommendations?filter=title:~%27ghost%27&limit=100 HTTP/1.1
Host: example.com
Authorization: Ghost <valid-admin-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -G \
  -H 'Authorization: Ghost <valid-admin-token>' \
  --data-urlencode "filter=title:~'ghost'" \
  --data-urlencode "limit=100" \
  https://example.com/ghost/api/admin/recommendations
```
- 影响：
  主要是查询复杂度放大或查询面扩展。
- 利用前提：
  需要后台身份。
- 现有防护：
  `order` / `include` 已收敛，降低了其他查询参数风险。
- 绕过/失败原因分析：
  如果 repository 层本身做了严格过滤校验，此风险会收敛为普通业务查询。

### 漏洞 2: `limit` 缺少本地上限，可能导致大结果集读取
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  当前控制器只把 `limit` 解析为整数，没有在本地设置硬上限。若全局限制未生效，大值 `limit` 可能放大响应体与数据库负载。
- 漏洞触发数据流：
  `limit` -> `RecommendationController.browse()` -> `RecommendationService.listRecommendations({limit})` -> repository 分页读取
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/recommendations?limit=10000&page=1 HTTP/1.1
Host: example.com
Authorization: Ghost <valid-admin-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -G \
  -H 'Authorization: Ghost <valid-admin-token>' \
  --data-urlencode "limit=10000" \
  --data-urlencode "page=1" \
  https://example.com/ghost/api/admin/recommendations
```
- 影响：
  资源消耗与后台接口变慢。
- 利用前提：
  需要后台身份，且数据量较大。
- 现有防护：
  可能存在更上层统一 limit cap，但在本调用链中未直接体现。
- 绕过/失败原因分析：
  若 API framework 或 repository 层已有最大分页限制，则影响有限。

## 5. 待验证点
- 需要继续检查 recommendation repository 对 `filter` 的底层实现，确认是否存在 NQL/SQL 风险。
- 需要运行态验证是否存在统一的 `limit` cap。
- 需要确认返回的 URL 字段是否会被管理前端不安全渲染。

## 6. 结论
该接口本身不触发即时外联，也没有明显的 SSRF 或开放重定向。主要风险仍然是后台查询接口常见的 `filter` 与 `limit` 边界问题。
