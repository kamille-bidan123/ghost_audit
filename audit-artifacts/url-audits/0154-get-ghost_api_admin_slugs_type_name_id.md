# 接口审计报告

## 1. 审计入口
- 审计函数：`api.slugs.generate`
- 路由/URL：`GET /ghost/api/admin/slugs/:type/:name/:id`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):200
  - [ghost/core/core/server/api/endpoints/slugs.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/slugs.js):17
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `type` | URL path | `post`/`tag`/`user` | 是 | 受白名单限制 |
| 路径参数 | `name` | URL path | string | 是 | 用于 slug 生成 |
| 路径参数 | `id` | URL path | string | 是 | 用作 `modelId` 排除当前对象 |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 不可调用 |

## 3. 数据流分析

1. 与无 `id` 版本共用同一控制器逻辑，但这里会把 `frame.options.id` 传给 `generateSlug(..., {modelId: frame.options.id})`。
2. `modelId` 的语义是“生成 slug 时排除当前对象自身冲突”，便于编辑既有对象时保持原 slug。
3. 由于 `status:'all'` 仍然启用，因此除当前 `id` 外，其余全部状态对象仍参与冲突检查。

## 4. 漏洞列表

### 漏洞 1: 可通过操控 `id` 做更精确的对象存在性探测
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  带 `id` 的版本允许攻击者指定一个“应被排除的当前对象”。通过切换 `id` 是否存在、是否命中真实对象，攻击者可以更细粒度地判断某个 slug 冲突究竟来自哪个对象集合，从而提高对象存在性枚举精度。
- 漏洞触发数据流：
  `GET /slugs/post/secret-launch/SOME_ID` -> `generateSlug(..., modelId=SOME_ID, status:'all')` -> 结果受“是否排除真实对象”影响。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/slugs/post/secret-launch/KNOWN_OR_GUESSED_ID HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/slugs/post/secret-launch/POST_ID' \
    -H 'Authorization: Ghost STAFF_TOKEN'
  ```
- 影响：
  可提高对隐藏帖子、标签或用户对象的枚举准确率。
- 利用前提：
  需要后台权限和候选对象 ID。
- 现有防护：
  `type` 受白名单限制。
- 绕过/失败原因分析：
  问题来自 `modelId` 让冲突探测拥有更多可控维度。

### 漏洞 2: 可被用作编辑面“当前对象校验探针”，泄露对象 ID 是否有效
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  如果传入的 `id` 恰好对应真实对象，生成结果可能与未带 `id` 时不同；若 `id` 无效，则不会产生排除效果。攻击者可利用这种差异侧信道判断某些对象 ID 是否有效。
- 漏洞触发数据流：
  同一 `type/name` 下，比较 `with id` 与 `without id` 返回结果差异 -> 推断 `id` 是否命中真实对象。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/slugs/user/admin/USER_ID HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/slugs/user/admin/USER_ID' \
    -H 'Authorization: Ghost TOKEN'
  curl -s 'https://target/ghost/api/admin/slugs/user/admin' \
    -H 'Authorization: Ghost TOKEN'
  ```
- 影响：
  提供对象 ID 有效性探测侧信道。
- 利用前提：
  需要后台权限。
- 现有防护：
  无显式节流。
- 绕过/失败原因分析：
  需要比较返回差异才能利用。

### 漏洞 3: 高频 `id` 变种探测可放大 slug 查重查询成本
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  与无 `id` 版本相比，这个接口更适合做自动化“候选 ID + 候选名称”笛卡尔积探测。虽然单次成本不高，但高频使用会放大底层查重查询压力。
- 漏洞触发数据流：
  高频 `GET /slugs/:type/:name/:id` -> `generateSlug()` -> 底层冲突检查。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/slugs/post/launch/ID HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  for id in $(cat ids.txt); do
    curl -s "https://target/ghost/api/admin/slugs/post/launch/$id" \
      -H 'Authorization: Ghost TOKEN'
  done
  ```
- 影响：
  主要是侦察和低到中等查询压力。
- 利用前提：
  需要后台权限。
- 现有防护：
  无显式 rate limit。
- 绕过/失败原因分析：
  需运行态验证底层查重成本。

## 5. 待验证点
- 需要实测有效/无效 `id` 下返回值差异的稳定性。
- 需要确认 `modelId` 是否接受任意字符串并如何处理类型不匹配。

## 6. 结论
`GET /ghost/api/admin/slugs/:type/:name/:id` 比无 `id` 版本更像一个精细化枚举探针。它没有直接写入能力，但会提升对内部对象和 ID 的旁路探测精度。
