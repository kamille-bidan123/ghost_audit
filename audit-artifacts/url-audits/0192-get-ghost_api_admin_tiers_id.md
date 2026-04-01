# 接口审计报告

## 1. 审计入口
- 审计函数：`api.tiers.read`
- 路由/URL：`GET /ghost/api/admin/tiers/:id`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):117
  - [tiers.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tiers.js):23
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | Tier ID | 是 | 目标 tier |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 可用 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):117 注册：`router.get('/tiers/:id', mw.authAdminApi, http(api.tiers.read));`
2. `tokenPermissionCheck` 对 `tiers GET` 放行 integration token。
3. endpoint 在 [tiers.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tiers.js):23：
   - 从 `frame.data.id` 获取 tier ID
   - 调用 `tiersService.api.read(id)`
4. `TiersAPI.read()` 在 [tiers-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/tiers/tiers-api.js):77：
   - 将字符串转为 `ObjectID`
   - repository `getById(id)`
5. 输出 serializer 在 [output/tiers.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/tiers.js):31 返回定价、试用和可见性详情。

## 4. 漏洞列表

### 漏洞 1: integration token 可读取任意单个 tier 的完整定价细节
- 结论：存在
- 漏洞等级：中高
- 漏洞原理：
  单 tier 详情接口会返回比列表更聚焦的配置细节，但当前 `tiers GET` 被 integration token 放行。攻击者可在枚举列表后按 ID 深入读取特定 tier 的价格、试用和 welcome page 设置。
- 漏洞触发数据流：
  `GET /ghost/api/admin/tiers/:id`
  -> `tokenPermissionCheck` 放行 `tiers GET`
  -> `api.tiers.read`
  -> `tiersService.api.read`
  -> `serializeTier()`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/tiers/64f0tier0123456789abcde HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/tiers/64f0tier0123456789abcde'
```
- 影响：
  可帮助攻击者精确分析单个高价值 tier 的定价策略和试用参数。
- 利用前提：
  需要有效 token，且已知 tier ID。
- 现有防护：
  需要ผ่าน Admin API 鉴权。
- 绕过/失败原因分析：
  tiers browse + read 组合后，侦察门槛很低。

### 漏洞 2: `ObjectID.createFromHexString` 对非法 ID 的错误路径值得关注
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  `TiersAPI.read()` 直接对传入的 `idString` 调用 `ObjectID.createFromHexString(idString)`。如果上层未统一处理异常，恶意构造的非法 ID 可能导致内部错误路径差异，用于接口存在性探测或错误回显分析。
- 漏洞触发数据流：
  `idString`
  -> `ObjectID.createFromHexString(idString)`
  -> 异常路径或正常 repository 查询
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/tiers/not-a-valid-objectid HTTP/1.1
Host: target
Authorization: Ghost TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H 'Authorization: Ghost TOKEN' \
  'https://target/ghost/api/admin/tiers/not-a-valid-objectid'
```
- 影响：
  主要是错误行为差异和探测价值，影响较低。
- 利用前提：
  需要后台访问权限。
- 现有防护：
  上层框架通常会把异常转成 API 错误响应。
- 绕过/失败原因分析：
  这更像鲁棒性问题，不是核心高危点。

## 5. 待验证点
- 非法 ObjectID 输入最终返回 400、404 还是 500。

## 6. 结论
该接口的主要风险是 integration token 可读取单个 tier 的完整定价详情。另有一个低优先级的输入鲁棒性待验证点。
