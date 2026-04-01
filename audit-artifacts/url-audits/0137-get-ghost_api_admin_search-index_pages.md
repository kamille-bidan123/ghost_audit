# 接口审计报告

## 1. 审计入口
- 审计函数：`api.searchIndex.fetchPages`
- 路由/URL：`GET /ghost/api/admin/search-index/pages`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):401
  - [ghost/core/core/server/api/endpoints/search-index.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/search-index.js):27
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | `search-index GET` 在 integration token allowlist 中 |

## 3. 数据流分析

1. 控制器固定构造查询：
   - `filter: 'type:page+status:[draft,published,scheduled]'`
   - `limit: '10000'`
   - `order: 'updated_at DESC'`
   - `columns: ['id','uuid','url','title','slug','status','published_at','visibility']`
2. 随后调用 `postsService.browsePosts(options)` 返回页面索引数据。
3. 调用方不能自定义筛选，但一次最多可取 10000 条页面索引记录。
4. `search-index` 在 integration token allowlist 中允许 `GET`，因此可被 integration token 直接调用。

## 4. 漏洞列表

### 漏洞 1: Integration token 可直接导出页面搜索索引，包含 draft/scheduled 页面信息
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口不仅返回已发布页面，还把 `draft` 和 `scheduled` 页面一起纳入固定查询。由于 `search-index GET` 在 integration token allowlist 中放行，token 泄露后可直接枚举未发布页面标题、slug、url、状态和可见性。
- 漏洞触发数据流：
  `Authorization: Ghost <integration token>` -> `tokenPermissionCheck` 放行 `search-index GET` -> `fetchPages()` 固定查询 draft/published/scheduled 页面 -> 返回索引。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/search-index/pages HTTP/1.1
  Host: target
  Authorization: Ghost <integration-token>
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/search-index/pages' \
    -H 'Authorization: Ghost INTEGRATION_TOKEN'
  ```
- 影响：
  泄露未上线页面的标题、slug、计划发布时间和可见性。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  无匿名访问。
- 绕过/失败原因分析：
  问题来自固定查询本身包含未发布对象。

### 漏洞 2: 一次返回最多 10000 条记录，存在批量情报抓取与中高成本查询风险
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  endpoint 固定 `limit=10000`，没有分页和频率控制。对大型站点来说，每次请求都会拉取大量页面索引数据，既方便批量抓取，也会增加数据库与序列化成本。
- 漏洞触发数据流：
  `GET /search-index/pages` -> 固定 10000 条查询 -> JSON 序列化返回。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/search-index/pages HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  while true; do
    curl -s 'https://target/ghost/api/admin/search-index/pages' \
      -H 'Authorization: Ghost TOKEN' > /dev/null
  done
  ```
- 影响：
  适合做一次性批量导出，也可能形成后台查询压力。
- 利用前提：
  需要后台权限或 integration token。
- 现有防护：
  固定字段列集合，避免返回全文。
- 绕过/失败原因分析：
  固定上限 10000 本身已足够大。

### 漏洞 3: 返回 `visibility` 与 `published_at`，可帮助攻击者推断页面发布策略
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  索引字段中包含 `visibility` 和 `published_at`。即使没有正文，攻击者也能据此推断内部/付费页面分布以及计划发布时间策略。
- 漏洞触发数据流：
  `fetchPages()` -> `columns` 包含 `visibility`, `published_at` -> 响应返回。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/search-index/pages HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/search-index/pages' \
    -H 'Authorization: Ghost TOKEN' | jq .
  ```
- 影响：
  增强对内容运营节奏和权限分层的判断能力。
- 利用前提：
  需要接口访问权限。
- 现有防护：
  无额外脱敏。
- 绕过/失败原因分析：
  属于情报最小化不足。

## 5. 待验证点
- 需要确认 `url` 对 draft 页面是否已经可解析或只是占位。
- 需要评估大型站点上单次 10000 条查询的实际成本。

## 6. 结论
`GET /ghost/api/admin/search-index/pages` 是典型的批量索引泄露接口，最大问题是把未发布页面也纳入了固定返回集合，且 integration token 可直接调用。
