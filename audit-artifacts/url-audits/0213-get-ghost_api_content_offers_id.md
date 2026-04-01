# 接口审计报告

## 1. 审计入口
- 审计函数：`api.offersPublic.read`
- 路由/URL：`GET /ghost/api/content/offers/:id`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):39
  - [offers-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/offers-public.js):10
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | offer id | 是 | 目标 offer |
| 查询参数 | `key` | Query string | content api secret | 是 | URL 中传递 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):39 注册：`router.get('/offers/:id', mw.authenticatePublic, http(api.offersPublic.read));`
2. 认证仍依赖 `req.query.key`。
3. endpoint 在 [offers-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/offers-public.js):10：
   - 调用 `offersService.api.getOffer(frame.data)`
   - 不存在则 404
4. 这允许持有 content key 的调用方按 ID 读取单个公开 offer。

## 4. 漏洞列表

### 漏洞 1: `?key=` 使公开 offer 读取接口存在被动凭据泄露面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  offer 详情接口常用于公开支付页，若前端直接请求该接口，content key 会出现在 URL 生态里并容易泄露。
- 漏洞触发数据流：
  `GET /ghost/api/content/offers/:id?key=...`
  -> `authenticateContentApiKey`
  -> `offersService.api.getOffer`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/offers/64f0offer?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/offers/64f0offer?key=CONTENT_KEY'
```
- 影响：
  泄露的 content key 可被用来枚举其它公开 content 资源。
- 利用前提：
  key 出现在 URL、日志或前端源码。
- 现有防护：
  brute-force limit。
- 绕过/失败原因分析：
  凭据传递方式是主要问题。

### 漏洞 2: 单个 offer 详情可暴露公开促销配置
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  持有 content key 的调用方可按 ID 精确读取 offer，对公开促销活动和折扣结构进行侦察。
- 漏洞触发数据流：
  `GET /ghost/api/content/offers/:id?key=...`
  -> `api.offersPublic.read`
  -> `offersService.api.getOffer({id})`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/offers/64f0offer?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/offers/64f0offer?key=CONTENT_KEY'
```
- 影响：
  可揭示单个促销对象的配置与状态。
- 利用前提：
  需要有效 content key 和可用 offer ID。
- 现有防护：
  不存在则 404。
- 绕过/失败原因分析：
  一旦列表或 ID 来源可得，读取门槛很低。

## 5. 待验证点
- Public offer DTO 暴露字段是否已做收缩。

## 6. 结论
该接口的主要风险是 key 泄露和公开促销对象的精确读取。
