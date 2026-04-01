# 接口审计报告

## 1. 审计入口
- 审计函数：`api.redirects.download`
- 路由/URL：`GET /ghost/api/admin/redirects/download`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):329 注册为 `GET /ghost/api/admin/redirects/download`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/redirects.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/redirects.js):8 的 `download`：
   - 动态读取 `customRedirects.api.getRedirectsFilePath()`
   - 根据扩展名把下载文件名设为 `redirects.json` 或 `redirects.yaml`
   - `response.format()` 根据实际文件格式返回 `json` 或 `plain`
   - `query()` 调用 `customRedirects.api.get()`
3. `customRedirects.api.get()` 位于 [ghost/core/core/server/services/custom-redirects/custom-redirects-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/custom-redirects/custom-redirects-api.js):244：
   - `getRedirectsFilePath()` 仅在固定 `basePath` 下查找 `redirects.yaml` 或 `redirects.json`
   - 若不存在则返回空数组
   - 若存在则读取固定文件并返回解析后的 redirect 配置或原始 YAML
4. 该接口不接受文件名等路径参数，路径来源固定于服务端 `basePath`。

## 4. 漏洞列表

### 漏洞 1: redirect 规则下载接口是站点路由策略导出面，凭证泄露后可用于精确收集跳转资产
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  该接口会导出整站自定义 redirect 规则，包括历史路径、目标路径和永久/临时跳转配置。对攻击者而言，这些规则可用于构建站点历史结构图、发现迁移痕迹、识别外部依赖或收集潜在高价值旧路径。
- 漏洞触发数据流：
  `GET /ghost/api/admin/redirects/download`
  -> `api.redirects.download`
  -> `customRedirects.api.getRedirectsFilePath()`
  -> `customRedirects.api.get()`
  -> 返回 redirect 配置
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/redirects/download HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -L 'https://target/ghost/api/admin/redirects/download' \
  -H 'Authorization: Ghost REDACTED' \
  -o redirects.yaml
```
- 影响：
  主要是信息收集与运营结构泄露。
- 利用前提：
  需要后台权限。
- 现有防护：
  `mw.authAdminApi`，且下载路径固定，不接受外部文件名。

## 5. 待验证点
- redirect 文件中是否允许外部绝对 URL，从而暴露第三方合作域名或潜在钓鱼跳转配置。
- integration token 是否可下载 redirect 规则。
- YAML/JSON 两种输出格式下的序列化差异。

## 6. 结论
该接口当前未见路径遍历或任意文件读取问题，因为读取目标固定在服务端 redirects 配置路径。风险主要是后台凭证泄露后的 redirect 策略外流。
