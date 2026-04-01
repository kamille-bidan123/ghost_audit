# 接口审计报告

## 1. 审计入口
- 审计函数：`api.tiersPublic.browse`
- 路由/URL：`GET /ghost/api/content/tiers`
- 文件位置：`ghost/core/core/server/web/api/endpoints/content/routes.js` -> `ghost/core/core/server/api/endpoints/tiers-public.js` -> `ghost/core/core/server/services/tiers/tiers-api.js`
- 认证要求：`mw.authenticatePublic`。需要 `?key=<content_api_key>` 或 `Authorization: GhostMembers <jwt>` 成员令牌；无凭据时 `authorizeContentApi` 拒绝。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 查询参数 | `key` | Querystring | Content API secret | 是 | 认证凭据 |
| 查询参数 | `limit` | Querystring | 数值/字符串 | 是 | endpoint 接受，但 service 返回单页全量语义 |
| 查询参数 | `fields` | Querystring | 字符串 | 是 | 影响输出字段 |
| 查询参数 | `filter` | Querystring | NQL 字符串 | 是 | 由 serializer 解析为 mongo query object |
| 查询参数 | `order` | Querystring | 字符串 | 是 | endpoint 接受 |
| 查询参数 | `debug` | Querystring | 布尔/字符串 | 是 | 调试参数 |
| 查询参数 | `page` | Querystring | 数值/字符串 | 是 | endpoint 接受 |
| Header | `Authorization` | Header | `GhostMembers <jwt>` | 是 | 可替代 content key |

## 3. 数据流分析
1. 路由定义位于 `ghost/core/core/server/web/api/endpoints/content/routes.js`：
   `router.get('/tiers', mw.authenticatePublic, http(api.tiersPublic.browse));`
2. `mw.authenticatePublic` 链路与其他 Content API 接口一致：
   `brute.contentApiKey` -> `authenticateContentApi` -> `authorizeContentApi` -> `cors()` -> `adminSSLAndHostRedirect` -> `prettyUrls`。
3. endpoint 位于 `ghost/core/core/server/api/endpoints/tiers-public.js` 的 `browse`：
   - 接受 `limit/fields/filter/order/debug/page`
   - `permissions: true`
   - `query(frame)` 调用 `tiersService.api.browse(frame.options)`
4. 输入序列化位于 `ghost/core/core/server/api/endpoints/utils/serializers/input/tiers.js` 的 `all`：
   - 若有 `filter`，使用 `@tryghost/nql-lang` 解析成对象；解析失败抛 `BadRequestError`
   - 对 Content API，强制附加 `active: true`
   - 对 Content API 默认加入 `withRelated = ['monthly_price','yearly_price','benefits']`
5. `tiersService` 包装器位于 `ghost/core/core/server/services/tiers/service.js`，实际 API 实现在 `ghost/core/core/server/services/tiers/tiers-api.js`。
6. `TiersAPI.browse(options)`：
   - 如果 `options.filter` 仍是字符串，直接报错
   - 调用 `repository.getAll(options)` 拿到所有匹配 tier
   - 返回单页结构 `{data, meta.pagination}`，`limit` 直接等于结果长度
7. `TierRepository.getAll(options)` 位于 `ghost/core/core/server/services/tiers/tier-repository.js`：
   - 将所有 Product 预加载到内存仓库
   - 使用 `@tryghost/nql` 在内存对象上执行过滤
8. 输出敏感点：
   - 公开 active tiers 列表
   - 默认包含月价、年价、benefits 等商业配置

## 4. 漏洞列表

### 漏洞 1: Content API key 仍通过查询参数传输，存在凭据泄露面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  与其他 Content API 接口一样，认证依赖 `req.query.key`。把内容读取凭据放在 URL 查询串中，会把 key 暴露给访问日志、浏览器历史和代理层。
- 漏洞触发数据流：
  `GET /ghost/api/content/tiers?key=...` -> `authenticateContentApiKey(req.query.key)` -> `tiersPublic.browse`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/tiers?key=0123456789abcdef HTTP/1.1
Host: example.com
Accept: application/json
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  "https://example.com/ghost/api/content/tiers?key=$CONTENT_KEY"
```
- 影响：
  泄露 content key 后，攻击者可持续抓取公开商业配置和其他 content API 数据。
- 利用前提：
  需要 key 泄露。
- 现有防护：
  content key 爆破有节流；key 类型必须为 `content`。
- 绕过/失败原因分析：
  不是服务端校验缺失，而是 URL 凭据设计的固有风险。

### 漏洞 2: 公开接口默认暴露 active tier 定价与 benefits，扩大商业配置暴露面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `serializers/input/tiers.all` 在 Content API 下强制附加 `active: true`，并默认包含 `monthly_price`、`yearly_price`、`benefits`。因此持有 content key 的第三方或前端集成可直接枚举站点所有 active tiers 的价格和权益说明。
- 漏洞触发数据流：
  `GET /ghost/api/content/tiers` -> `authenticatePublic` -> `serializers/input/tiers.all(forceActiveFilter + defaultRelations)` -> `tiersService.api.browse` -> `TierRepository.getAll`.
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/tiers?key=0123456789abcdef HTTP/1.1
Host: example.com
Accept: application/json
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  "https://example.com/ghost/api/content/tiers?key=$CONTENT_KEY"
```
- 影响：
  商业定价、会员权益和 active/archived 状态边界被清晰暴露，便于竞争情报收集和镜像站点搭建。
- 利用前提：
  需要有效 content key 或成员令牌。
- 现有防护：
  Content API 仅返回 `active: true` 的 tiers，不暴露 archived tiers。
- 绕过/失败原因分析：
  这是接口设计面的公开暴露，不是越权。

### 漏洞 3: 过滤在内存仓库上执行，复杂 filter 可能放大应用层 CPU 成本
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  `TierRepository.getAll` 不是把 filter 下推给数据库，而是先从内存仓库中过滤。对 tier 数量通常不是大问题，但若 filter 复杂或调用频繁，会把成本集中到应用层。
- 漏洞触发数据流：
  `filter` -> `serializers/input/tiers.all(nql.parse)` -> `TiersAPI.browse` -> `TierRepository.getAll` -> `filter.queryJSON(this.toPrimitive(item))`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/tiers?key=0123456789abcdef&filter=visibility:public HTTP/1.1
Host: example.com
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  "https://example.com/ghost/api/content/tiers?key=$CONTENT_KEY&filter=visibility:public"
```
- 影响：
  可能造成轻度 CPU 额外消耗和缓存碎片。
- 利用前提：
  需要有效 content key。
- 现有防护：
  tier 数量通常有限；Content API 结果可被公开缓存。
- 绕过/失败原因分析：
  当前证据不足以证明实质 DoS，但确实不是最优执行路径。

## 5. 待验证点
- 需要运行态确认 `fields` 是否可以显式收缩价格/benefits 字段，或是否仍会被默认关系补回。
- 应继续确认成员 JWT 与 content key 在 tiers 接口上的返回面是否完全一致。

## 6. 结论
该接口的主要风险是公开商业配置暴露，而不是传统注入。服务端对 Content API 做了 active-only 收缩，但仍默认公开定价与权益数据，且认证 key 通过查询参数传输放大了泄露后果。
