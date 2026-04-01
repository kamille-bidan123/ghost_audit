# 接口审计报告

## 1. 审计入口
- 审计函数：`api.searchIndex.fetchTags`
- 路由/URL：`GET /ghost/api/admin/search-index/tags`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):402
  - [ghost/core/core/server/api/endpoints/search-index.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/search-index.js):46
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | `search-index GET` 在 integration token allowlist 中 |

## 3. 数据流分析

1. 控制器固定查询：
   - `limit: '10000'`
   - `order: 'updated_at DESC'`
   - `columns: ['id','slug','name','url']`
2. 调用 `models.Tag.findPage(options)` 返回标签索引。
3. 无分页参数输入，单次最多返回 10000 条标签索引。
4. integration token 可直接调用。

## 4. 漏洞列表

### 漏洞 1: Integration token 可批量导出全部标签索引，便于内容结构情报收集
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  标签名和 slug 往往直接反映内容分类和选题方向。该接口允许 integration token 一次性导出最多 10000 条标签，适合做站点结构情报收集。
- 漏洞触发数据流：
  `Authorization: Ghost <integration token>` -> `fetchTags()` -> `Tag.findPage(limit=10000)` -> 返回标签索引。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/search-index/tags HTTP/1.1
  Host: target
  Authorization: Ghost <integration-token>
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/search-index/tags' \
    -H 'Authorization: Ghost INTEGRATION_TOKEN'
  ```
- 影响：
  泄露站点分类体系和运营方向。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  无匿名访问。
- 绕过/失败原因分析：
  这是接口设计允许的索引暴露。

### 漏洞 2: 固定 10k 返回上限适合批量镜像与高频轮询
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  单次返回量大且成本低，攻击者可以高频轮询抓取标签变化，或批量镜像标签体系。
- 漏洞触发数据流：
  `GET /search-index/tags` -> `findPage(limit=10000)` -> JSON 返回。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/search-index/tags HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  watch -n 5 "curl -s 'https://target/ghost/api/admin/search-index/tags' -H 'Authorization: Ghost TOKEN' | sha256sum"
  ```
- 影响：
  主要是侦察和变更监控风险。
- 利用前提：
  需要后台权限或 integration token。
- 现有防护：
  无显式 rate limit。
- 绕过/失败原因分析：
  更多是低成本枚举。

### 漏洞 3: 返回 `url` 字段，帮助攻击者快速建立标签导航与内容聚合入口映射
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  除 slug 外，接口还直接返回标签 URL，使攻击者无需额外计算就能建立访问路径映射。
- 漏洞触发数据流：
  `Tag.findPage()` -> 返回 `url` -> 调用方直接获得标签访问路径。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/search-index/tags HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/search-index/tags' \
    -H 'Authorization: Ghost TOKEN' | jq .
  ```
- 影响：
  提升自动化内容映射效率。
- 利用前提：
  需要接口访问权限。
- 现有防护：
  无额外脱敏。
- 绕过/失败原因分析：
  属于信息最小化不足。

## 5. 待验证点
- 需要确认是否存在内部/隐藏标签也会通过该接口返回。

## 6. 结论
`GET /ghost/api/admin/search-index/tags` 主要是结构情报暴露接口，风险低于 posts/pages，但 integration token 可用使其依然值得关注。
