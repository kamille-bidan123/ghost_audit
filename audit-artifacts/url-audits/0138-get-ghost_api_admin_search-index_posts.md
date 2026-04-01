# 接口审计报告

## 1. 审计入口
- 审计函数：`api.searchIndex.fetchPosts`
- 路由/URL：`GET /ghost/api/admin/search-index/posts`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):400
  - [ghost/core/core/server/api/endpoints/search-index.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/search-index.js):8
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | `search-index GET` 在 integration token allowlist 中 |

## 3. 数据流分析

1. 控制器固定查询：
   - `filter: 'type:post+status:[draft,published,scheduled,sent]'`
   - `limit: '10000'`
   - `columns: ['id','uuid','url','title','slug','status','published_at','visibility']`
2. 最终通过 `postsService.browsePosts(options)` 返回帖子搜索索引数据。
3. 返回集合包含 `draft`、`scheduled`、`sent`，而不是仅公开发布内容。
4. `search-index` 支持 integration token 调用。

## 4. 漏洞列表

### 漏洞 1: Integration token 可枚举 draft/scheduled/sent 帖子索引，未发布内容暴露面明显
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  固定过滤条件明确把 `draft,published,scheduled,sent` 全纳入返回范围。token 泄露后，攻击者可以一次性获得大量未公开帖子的标题、slug、URL、状态和发布时间信息。
- 漏洞触发数据流：
  `GET /search-index/posts` -> 固定查询非公开状态帖子 -> JSON 返回 -> token 调用者可批量下载。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/search-index/posts HTTP/1.1
  Host: target
  Authorization: Ghost <integration-token>
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/search-index/posts' \
    -H 'Authorization: Ghost INTEGRATION_TOKEN'
  ```
- 影响：
  泄露未发布选题、发布时间和可见性。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  无匿名访问。
- 绕过/失败原因分析：
  问题来自 endpoint 固定包含未发布状态。

### 漏洞 2: 10k 固定批量索引返回可被滥用为内容情报抓取与查询放大器
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口没有分页，而是直接抓取最多 10000 条帖子索引。恶意用户可反复请求以完成内容情报同步，并在大站点上放大查询与序列化成本。
- 漏洞触发数据流：
  `GET /search-index/posts` -> 单次返回大批量索引 -> 重复拉取。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/search-index/posts HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  for i in $(seq 1 100); do
    curl -s 'https://target/ghost/api/admin/search-index/posts' \
      -H 'Authorization: Ghost TOKEN' > /dev/null
  done
  ```
- 影响：
  造成批量信息下载与后台负载压力。
- 利用前提：
  需要后台权限或 integration token。
- 现有防护：
  固定字段列集合，未返回正文。
- 绕过/失败原因分析：
  即便没有正文，索引情报价值仍然很高。

### 漏洞 3: `sent` 状态可暴露已发送邮件帖子与普通发布帖子区分
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  结果中的 `status` 包含 `sent`，会帮助攻击者区分“已作为邮件发送”的帖子和普通内容，便于针对邮件营销内容做专门分析。
- 漏洞触发数据流：
  `fetchPosts()` -> `status` 字段返回 `sent` 值 -> 响应暴露邮件化内容状态。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/search-index/posts HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/search-index/posts' \
    -H 'Authorization: Ghost TOKEN' | jq .
  ```
- 影响：
  增强运营情报推断能力。
- 利用前提：
  需要接口访问权限。
- 现有防护：
  无字段级脱敏。
- 绕过/失败原因分析：
  属于信息最小化问题。

## 5. 待验证点
- 需要确认 `url` 和 `visibility` 对 draft/scheduled 帖子的真实含义。
- 需要在大内容库上评估固定 10000 条查询开销。

## 6. 结论
`GET /ghost/api/admin/search-index/posts` 是高价值未发布内容索引口。对安全研究来说，它比普通列表接口更危险，因为它把未发布状态和邮件相关状态一起暴露出来，且 integration token 可直接调用。
