# 接口审计报告

## 1. 审计入口
- 审计函数：`api.pages.copy`
- 路由/URL：`POST /ghost/api/admin/pages/:id/copy`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js` -> `ghost/core/core/server/api/endpoints/pages.js` -> `ghost/core/core/server/services/posts/posts-service.js`
- 认证要求：`mw.authAdminApi`；权限声明为 `permissions: {docName: 'posts', method: 'add'}`。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 路径参数 | `id` | URL `/pages/:id/copy` | 字符串 | 是 | 复制源对象 ID |
| 查询参数 | `formats` | Querystring | 字符串 | 是 | 影响回包格式 |
| 认证凭据 | Session / Admin Token / Integration Token | Header/Cookie | Cookie / `Authorization` | 是 | integration token 允许 `pages -> POST` |

## 3. 数据流分析
1. 路由定义：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
   `router.post('/pages/:id/copy', mw.authAdminApi, http(api.pages.copy));`
2. `mw.authAdminApi` 与前述接口一致；`tokenPermissionCheck` 对 integration token 放行 `pages -> POST`。
3. endpoint 位于 `ghost/core/core/server/api/endpoints/pages.js` 的 `copy`：
   - `options: ['id','formats']`
   - 仅校验 `id` 必填
   - `query(frame)` 直接调用 `postsService.copyPost(frame)`
4. 输入序列化位于 `ghost/core/core/server/api/endpoints/utils/serializers/input/pages.js` 的 `copy`：
   - 只做 `defaultFormat(frame)` 与 `defaultRelations(frame)`
   - 没有调用 `forcePageFilter(frame)`，也没有把 `type` 约束为 `page`
5. `postsService.copyPost` 位于 `ghost/core/core/server/services/posts/posts-service.js`：
   - 先执行 `this.models.Post.findOne({id: frame.options.id, status: 'all'}, frame.options)`
   - 读取源对象后，挑选标题、正文、图片、可见性、代码注入、自定义模板等字段
   - 复制作者、标签、`posts_meta`、tiers
   - 把 `status` 强制改为 `draft`
   - 最后执行 `this.models.Post.add(newPostData, frame.options)` 写入新对象
6. 关键点：
   - 源对象查询没有附加 `type:page` 过滤
   - `newPostData` 显式保留了源对象的 `type`
   - 因此该接口能复制任何 `Post` 记录，而不只是一条 `page`
7. `location` 响应头通过 `postsService.generateCopiedPostLocationFromUrl` 生成，依赖 API framework 产出的 URL 进行路径重写。

## 4. 漏洞列表

### 漏洞 1: 资源类型混淆，`/pages/:id/copy` 可复制任意 post
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  页面复制接口本应只处理 `type:page`。但 `api.pages.copy` 的输入序列化没有调用 `forcePageFilter`，而 `postsService.copyPost` 又直接以 `id + status:all` 查询 `models.Post.findOne`，随后保留源对象的 `type` 写回。结果是：向 `/pages/:id/copy` 提交一个普通文章 `post` 的 `id`，也会被成功复制。
- 漏洞触发数据流：
  `POST /ghost/api/admin/pages/:id/copy` -> `api.pages.copy` -> `serializers/input/pages.copy`（未强制 `type:page`） -> `postsService.copyPost` -> `models.Post.findOne({id,status:'all'})` -> `newPostData.type = existingPost.type` -> `models.Post.add(newPostData)`.
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/pages/662f11114b0f4e0012ab9999/copy HTTP/1.1
Host: example.com
Authorization: Ghost <token>
Accept: application/json
```
说明：其中 `662f11114b0f4e0012ab9999` 可是一个普通文章 `post` 的 ID，而不是 page 的 ID。
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H "Authorization: Ghost $TOKEN" \
  "https://example.com/ghost/api/admin/pages/$POST_ID/copy"
```
- 影响：
  资源边界被破坏。调用方可借“页面复制”接口复制任意文章，包括草稿、定时和已发文文章，造成权限语义混乱，也会误导日志、审计和 API 客户端。
- 利用前提：
  需要具备 `posts add` 权限或可用 integration token。
- 现有防护：
  仅有认证和 `id` 必填校验。
- 绕过/失败原因分析：
  这是当前代码路径上的直接逻辑缺口，不需要绕过；修复点应在 `serializers/input/pages.copy` 或 `postsService.copyPost` 中强制 `type:page`。

### 漏洞 2: 可复制 `status:all` 的非公开内容
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `copyPost` 读取源对象时显式使用 `status:'all'`，复制结果强制为 `draft`。因此只要拿到目标 ID，就可以把草稿、定时或 sent-only 文章复制出一份新的草稿副本。
- 漏洞触发数据流：
  `POST /pages/:id/copy` -> `postsService.copyPost` -> `models.Post.findOne({id,status:'all'})` -> 复制正文与元数据 -> 新建草稿。
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/pages/662f22224b0f4e0012ab8888/copy HTTP/1.1
Host: example.com
Authorization: Ghost <token>
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H "Authorization: Ghost $TOKEN" \
  "https://example.com/ghost/api/admin/pages/$DRAFT_POST_ID/copy"
```
- 影响：
  高价值草稿或定时内容可被绕过原业务入口复制，扩大后台内容扩散面。
- 利用前提：
  需要后台身份与目标 ID。
- 现有防护：
  无 `type` / `status` 级别收缩。
- 绕过/失败原因分析：
  并非绕过，而是接口当前即允许。

## 5. 待验证点
- 需要继续确认复制后 `location` 头在“以 pages 路由复制 post”时是否会产生错误路径或错误资源类型展示。
- 应继续审计前端管理端是否假定 `/pages/:id/copy` 永远返回 page，若是，可能诱发 UI 状态错乱或越权后续操作。

## 6. 结论
这是本批接口里证据最充分的逻辑问题。`/ghost/api/admin/pages/:id/copy` 没有把复制源限制为 `type:page`，实际可复制任意 `post` 记录，属于明确的资源类型边界缺失。
