# 接口审计报告

## 1. 审计入口
- 审计函数：`api.recommendationsPublic.browse`
- 路由/URL：`GET /ghost/api/content/recommendations`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):45
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `key` | Content API 鉴权 | 内容 API key | 是 | 公开 API 访问凭证 |
| 查询参数 | `limit` | `frame.options.limit` | 整数 | 是 | 默认 `5` |
| 查询参数 | `page` | `frame.options.page` | 整数 | 是 | 默认 `1` |
| 查询参数 | `filter` | `frame.options.filter` | 字符串 | 是 | 进入 repository 查询 |
| 查询参数 | `order` | `frame.options.order` | 字符串 | 是 | 经过白名单映射 |
| 响应数据源 | recommendation 元数据 | 数据库存储 | 标题/摘要/URL/图片 | 间接可控 | 多数来源于后台录入或外部抓取结果 |

## 3. 数据流分析
1. 路由定义位于 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):45：
   `router.get('/recommendations', mw.authenticatePublic, http(api.recommendationsPublic.browse));`
2. 请求经 `mw.authenticatePublic` 完成 Content API 鉴权。
3. endpoint 位于 [recommendations-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/recommendations-public.js)：
   - 允许 `limit`、`order`、`page`、`filter`
   - 直接调用 `recommendations.controller.browse(frame)`
4. `RecommendationController.browse()` 位于 [recommendation-controller.ts](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/recommendations/service/recommendation-controller.ts)：
   - `page/limit` 解析为整数
   - `order` 通过 `RecommendationOrderMap` 收敛
   - `include` 在公开接口中未暴露
   - `filter` 作为字符串传入 service
5. 随后调用 `countRecommendations()` 与 `listRecommendations()` 从 repository 取数据并序列化。
6. 该请求路径中没有调用 `recommendationMetadataService.fetch()`、`oembedService`、`externalRequest` 或 webmention 发送逻辑。
7. 因此这个接口不是即时对外抓取接口，而是公开暴露“已存储 recommendation 元数据”的读取接口。

## 4. 漏洞列表

### 漏洞 1: 公开接口会把外部抓取得到的 recommendation 元数据原样暴露给前端消费者，存在下游渲染风险
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  recommendation 的 `title`、`excerpt`、`url`、`featured_image`、`favicon` 很多来自后台录入或后台对外部站点的元数据抓取。该接口会把这些字段以 JSON 形式公开返回。接口本身不执行 HTML 渲染，因此这里不是直接 XSS，但如果主题、Portal 或第三方使用方对这些字段进行不安全拼接，可能形成钓鱼链接、混淆跳转或客户端注入问题。
- 漏洞触发数据流：
  后台新增/编辑 recommendation 并写入外部元数据 -> `GET /ghost/api/content/recommendations` -> `RecommendationController.#serialize()` -> 前端/第三方消费者渲染这些字段
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/recommendations?key=<content-api-key>&limit=5 HTTP/1.1
Host: example.com
```
- 漏洞利用脚本或命令行：
```bash
curl -G \
  --data-urlencode 'key=<content-api-key>' \
  --data-urlencode 'limit=5' \
  https://example.com/ghost/api/content/recommendations
```
- 影响：
  风险主要体现在下游消费者，而不是这个 API 本身。
- 利用前提：
  攻击者此前已能影响 recommendation 元数据。
- 现有防护：
  当前接口只返回 JSON，不直接生成 HTML。
- 绕过/失败原因分析：
  如果所有消费者都严格转义并限制 URL 跳转，则风险很低。

### 漏洞 2: `filter` 与 `limit` 仍是公开可控查询面，存在资源消耗与查询边界风险
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  公开接口虽然对 `order` 做了白名单映射，但 `filter` 直接下传到 repository，`limit` 也未在控制器本地体现硬上限。若底层统一限制不足，可能被用于放大响应体、增加查询复杂度或做批量枚举。
- 漏洞触发数据流：
  `GET /ghost/api/content/recommendations?filter=...&limit=...` -> `RecommendationController.browse()` -> `RecommendationService.listRecommendations({filter, limit})`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/recommendations?key=<content-api-key>&limit=10000&page=1 HTTP/1.1
Host: example.com
```
- 漏洞利用脚本或命令行：
```bash
curl -G \
  --data-urlencode 'key=<content-api-key>' \
  --data-urlencode 'limit=10000' \
  --data-urlencode "filter=title:~'ghost'" \
  https://example.com/ghost/api/content/recommendations
```
- 影响：
  主要是公开数据枚举和资源消耗。
- 利用前提：
  需要有效的 content API key。
- 现有防护：
  `order` 字段受白名单控制；Content API 本身通常是面向公开集成的低敏接口。
- 绕过/失败原因分析：
  若框架层存在统一分页上限和过滤语法校验，则风险会进一步收敛。

## 5. 待验证点
- 需要追踪 recommendation repository 的过滤实现，确认 `filter` 是否经过 NQL/SQL 安全处理。
- 需要确认 Portal、主题和第三方集成如何消费该 API 返回的 `url/featured_image/favicon` 字段。
- 需要运行态验证 Content API 的统一 `limit` cap。

## 6. 结论
这个公开接口本身不触发外联，也没有直接 SSRF。它的风险主要在两点：一是公开暴露了来自外部抓取链路的 recommendation 元数据，二是仍然保留公开查询面的 `filter/limit` 边界问题。整体风险低于本批次中的 webhook 和 recommendation 写接口。
