# 接口审计报告

## 1. 审计入口
- 审计函数：`api.slugs.generate`
- 路由/URL：`GET /ghost/api/admin/slugs/:type/:name`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):199
  - [ghost/core/core/server/api/endpoints/slugs.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/slugs.js):17
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `type` | URL path | `post`/`tag`/`user` | 是 | 受白名单约束 |
| 路径参数 | `name` | URL path | string | 是 | 用于生成 slug |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 不可调用 |

## 3. 数据流分析

1. 控制器 [ghost/core/core/server/api/endpoints/slugs.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/slugs.js):17：
   - 校验 `type` 仅允许 `post/tag/user`
   - 要求 `name`
   - 调用 `models.Base.Model.generateSlug(allowedTypes[type], name, {status:'all', modelId: undefined})`
2. `generateSlug(..., {status:'all'})` 会在目标模型的全部状态集合里检测 slug 冲突，而不仅限于已公开对象。
3. 若生成失败返回 500，否则返回一个可用 slug 值。

## 4. 漏洞列表

### 漏洞 1: 基于冲突结果可枚举隐藏对象名称/slug 是否已存在
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口按 `status:'all'` 检查冲突，这意味着即便某个 post/tag/user 尚未公开或已软删除，其 slug 占用情况仍会影响返回值。攻击者可通过输入候选名称，观察返回 slug 是否被追加后缀，从而推断内部对象是否存在。
- 漏洞触发数据流：
  `GET /slugs/post/secret-launch` -> `generateSlug(..., status:'all')` -> 若已存在同名/同 slug 对象则返回带后缀的新 slug。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/slugs/post/secret-launch HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/slugs/post/secret-launch' \
    -H 'Authorization: Ghost STAFF_TOKEN'
  ```
- 影响：
  可用于枚举未发布文章、隐藏标签或内部用户名是否存在。
- 利用前提：
  需要后台权限。
- 现有防护：
  `type` 白名单限制了探测对象范围。
- 绕过/失败原因分析：
  冲突检测本身就是旁路信息源。

### 漏洞 2: 可被高频调用作为低成本名称探测器，存在信息侦察与轻度 DoS 面
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  单次调用代价低，但可以自动化地对大量候选名称做 slug 冲突探测，从而构建内部内容/用户命名词典。同时会增加数据库查重压力。
- 漏洞触发数据流：
  高频 `GET /slugs/:type/:name` -> `generateSlug()` -> 冲突查询。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/slugs/user/admin HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  for n in admin editor launch secret roadmap; do
    curl -s "https://target/ghost/api/admin/slugs/post/$n" \
      -H 'Authorization: Ghost TOKEN'
  done
  ```
- 影响：
  主要是名称侦察和低强度查询压力。
- 利用前提：
  需要后台权限。
- 现有防护：
  无显式 rate limit。
- 绕过/失败原因分析：
  需要结合底层 slug 生成实现评估真实成本。

### 漏洞 3: 返回行为可反映不同模型类型的命名占用规则，便于攻击者推断对象类别分布
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  `post/tag/user` 共享同一接口，但底层模型不同。批量探测不同 type 的同名输入，可帮助攻击者判断站点更偏向哪类对象已占用某些关键名称。
- 漏洞触发数据流：
  `type + name` -> 不同模型调用 `generateSlug()` -> 返回结果差异。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/slugs/tag/security HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  for t in post tag user; do
    curl -s "https://target/ghost/api/admin/slugs/$t/security" \
      -H 'Authorization: Ghost TOKEN'
  done
  ```
- 影响：
  强化命名层面的情报收集。
- 利用前提：
  需要后台权限。
- 现有防护：
  无。
- 绕过/失败原因分析：
  需结合实际返回格式进一步验证利用精度。

## 5. 待验证点
- 需要实际验证不同冲突场景下返回 slug 的具体格式。
- 需要确认 `generateSlug()` 是否会把软删除对象也纳入冲突判断。

## 6. 结论
`GET /ghost/api/admin/slugs/:type/:name` 不是高危写面，但它是典型的旁路探测接口。最大的价值在于利用 slug 冲突去推断内部对象存在性。
