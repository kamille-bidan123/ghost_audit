# 接口审计报告

## 1. 审计入口
- 审计函数：`api.pages.read`
- 路由/URL：`GET /ghost/api/admin/pages/slug/:slug`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js` -> `ghost/core/core/server/api/endpoints/pages.js`
- 认证要求：`mw.authAdminApi`；权限声明为 `permissions: {docName: 'posts', unsafeAttrs: ['status','authors','visibility']}`。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 路径参数 | `slug` | URL `/pages/slug/:slug` | 字符串 | 是 | 进入 `frame.data.slug` |
| 查询参数 | `include` | Querystring | 字符串 | 是 | allowlist 同 `pages.read` |
| 查询参数 | `fields` | Querystring | 字符串 | 是 | 影响输出列 |
| 查询参数 | `formats` | Querystring | 字符串 | 是 | 默认 `mobiledoc,lexical` |
| 查询参数 | `debug` | Querystring | 布尔/字符串 | 是 | 调试辅助 |
| 查询参数 | `absolute_urls` | Querystring | 布尔/字符串 | 是 | URL 输出控制 |
| 认证凭据 | Session / Admin Token / Integration Token | Header/Cookie | Cookie / `Authorization` | 是 | integration token 允许 `pages -> GET` |

## 3. 数据流分析
1. 路由定义：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
   `router.get('/pages/slug/:slug', mw.authAdminApi, http(api.pages.read));`
2. `mw.authAdminApi` 认证链同 `GET /pages/:id`。
3. endpoint 仍然是 `ghost/core/core/server/api/endpoints/pages.js` 的 `read`，区别只在于 `frame.data.slug` 替代 `frame.data.id`。
4. 输入序列化位于 `ghost/core/core/server/api/endpoints/utils/serializers/input/pages.js` 的 `read`：
   - 强制附加 `type:page`
   - 对 Admin API 强制附加 `status:[draft,published,scheduled]`
   - 默认返回 `mobiledoc,lexical` 与多组关联关系
5. 数据读取位于 `ghost/core/core/server/models/post.js` 的 `findOne`，通过 `slug + filter` 查找单个页面。
6. 输出阶段通过 `Post.parse` 把正文相关 URL 转为绝对 URL，并将对象返回给调用方。

## 4. 漏洞列表

### 漏洞 1: 通过 slug 可稳定枚举草稿页面与编辑源内容
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  与 `GET /pages/:id` 一样，该接口对 integration token 开放，并默认返回 `mobiledoc,lexical`。不同点是这里使用可预测的 `slug` 作为定位键，因此在 token 泄露场景下更利于脚本化猜测和枚举页面内容。
- 漏洞触发数据流：
  `GET /ghost/api/admin/pages/slug/:slug` -> `tokenPermissionCheck(allowlisted pages GET)` -> `api.pages.read` -> `serializers/input/pages.read` -> `models.Post.findOne({slug}, options)`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/pages/slug/about?formats=mobiledoc,lexical HTTP/1.1
Host: example.com
Authorization: Ghost <token>
Accept: application/json
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H "Authorization: Ghost $TOKEN" \
  "https://example.com/ghost/api/admin/pages/slug/about?formats=mobiledoc,lexical"
```
- 影响：
  比按 ID 读取更容易被批量枚举，泄露草稿页面、内容结构和作者关系。
- 利用前提：
  需要有效后台 token。
- 现有防护：
  需要后台认证；类型与状态被强制过滤为 page 且不含 `sent`。
- 绕过/失败原因分析：
  无需绕过，风险来自凭据泄露后的高价值读取面。

### 漏洞 2: slug 路由上的内容渲染风险会沿读取链放大
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  该接口返回的对象同样包含富文本与代码注入类字段。若管理端存在“根据 slug 获取并直接预览”的功能，存储型恶意内容可能更容易被 UI 自动加载触发。
- 漏洞触发数据流：
  写入接口持久化恶意内容 -> 本接口按 slug 读取 -> 前端根据 slug 自动预览或编辑。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/pages/slug/<known-slug>?include=authors,tags HTTP/1.1
Host: example.com
Authorization: Ghost <token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H "Authorization: Ghost $TOKEN" \
  "https://example.com/ghost/api/admin/pages/slug/$SLUG?include=authors,tags"
```
- 影响：
  可能为持久化 XSS 链提供稳定读取入口。
- 利用前提：
  需要已有恶意内容进入数据库，且前端存在不安全渲染点。
- 现有防护：
  该接口本身只负责读取。
- 绕过/失败原因分析：
  当前证据仍不足以证明最终可执行。

## 5. 待验证点
- 需要结合管理端“按 slug 打开编辑器”的具体实现确认是否存在自动渲染/预取逻辑。
- 应继续检查 slug 是否在日志、分析或引用链接中暴露，从而降低枚举成本。

## 6. 结论
该接口与按 ID 读取的核心风险一致，但因为 `slug` 更可预测，所以在 token 泄露场景下更适合脚本化枚举。未见直接 SQL 注入或类型混淆证据。
