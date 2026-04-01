# 接口审计报告

## 1. 审计入口
- 审计函数：`api.searchIndex.fetchUsers`
- 路由/URL：`GET /ghost/api/admin/search-index/users`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):403
  - [ghost/core/core/server/api/endpoints/search-index.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/search-index.js):64
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | `search-index GET` 在 integration token allowlist 中 |

## 3. 数据流分析

1. 控制器固定查询：
   - `limit: '10000'`
   - `order: 'updated_at DESC'`
   - `columns: ['id','slug','url','name','profile_image']`
2. 调用 `models.User.findPage(options)` 返回用户搜索索引。
3. 返回的不是最小匿名化标识，而是用户 ID、slug、name、profile_image、url。
4. integration token 可直接调用。

## 4. 漏洞列表

### 漏洞 1: Integration token 可批量导出用户索引，泄露作者/员工身份信息
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  接口返回用户 ID、slug、name、profile_image、url，足以完整枚举站点作者/后台用户可公开标识。integration token 泄露后可直接批量导出这些身份信息。
- 漏洞触发数据流：
  `Authorization: Ghost <integration token>` -> `fetchUsers()` -> `User.findPage(limit=10000)` -> 用户索引返回。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/search-index/users HTTP/1.1
  Host: target
  Authorization: Ghost <integration-token>
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/search-index/users' \
    -H 'Authorization: Ghost INTEGRATION_TOKEN'
  ```
- 影响：
  泄露作者/员工身份集合，为定向钓鱼和社工提供基础名单。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  无匿名访问。
- 绕过/失败原因分析：
  问题来自索引设计直接暴露身份字段。

### 漏洞 2: 返回 `profile_image` 与 `url`，有助于构建高仿身份画像
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  除姓名外，接口还返回头像和用户 URL。攻击者可以快速构造高仿作者资料页、钓鱼邮件头像和社工材料。
- 漏洞触发数据流：
  `User.findPage()` -> `columns` 包含 `profile_image`, `url`, `name` -> 响应返回。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/search-index/users HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/search-index/users' \
    -H 'Authorization: Ghost TOKEN' | jq .
  ```
- 影响：
  提高定向钓鱼和品牌仿冒质量。
- 利用前提：
  需要接口访问权限。
- 现有防护：
  无额外脱敏。
- 绕过/失败原因分析：
  属于信息最小化不足。

### 漏洞 3: 固定 10k 返回便于高频身份枚举和后台查询放大
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  单次最多返回 10000 个用户索引，适合做身份名录同步和变更监控；在大型实例上也可能放大查询成本。
- 漏洞触发数据流：
  `GET /search-index/users` -> `User.findPage(limit=10000)` -> JSON 返回。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/search-index/users HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  while true; do
    curl -s 'https://target/ghost/api/admin/search-index/users' \
      -H 'Authorization: Ghost TOKEN' > /dev/null
  done
  ```
- 影响：
  主要是侦察与低到中等查询压力。
- 利用前提：
  需要后台权限或 integration token。
- 现有防护：
  未见显式 rate limit。
- 绕过/失败原因分析：
  需要结合用户数量评估成本。

## 5. 待验证点
- 需要确认接口是否返回所有后台用户，还是仅作者可见用户。

## 6. 结论
`GET /ghost/api/admin/search-index/users` 是作者/员工身份索引接口。由于 integration token 可直接访问，其社工和身份情报价值较高。
