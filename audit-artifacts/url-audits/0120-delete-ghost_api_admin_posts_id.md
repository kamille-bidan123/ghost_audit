# 接口审计报告

## 1. 审计入口
- 审计函数：`api.posts.destroy`
- 路由/URL：`DELETE /ghost/api/admin/posts/:id`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.options.id` | post id | 是 | 目标文章 ID |
| Query | `include` | `frame.options.include` | 关联列表 | 是 | 仅允许预定义 includes |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):38 注册为 `DELETE /ghost/api/admin/posts/:id`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/posts.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/posts.js):275 的 `destroy`：
   - 校验 `id`
   - `permissions: {unsafeAttrs: ['status','authors','visibility']}`
   - 直接调用 `models.Post.destroy({...frame.options, require: true})`
3. 路径中未经过 `postsService`，也未见二次确认、草稿/已发布差异化保护或邮件发送状态附加校验。
4. 该操作属于单对象 destructive 删除，响应为 `204`，并设置 `cacheInvalidate: true`。

## 4. 漏洞列表

### 漏洞 1: 单篇文章删除为高破坏性接口，但仅依赖普通后台鉴权
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口对已认证后台调用方直接开放文章删除，没有额外的 owner-only、近期再认证或二次确认机制。一旦后台 token/session 泄露，攻击者可以精确删除指定文章，破坏内容资产并制造运营影响。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/posts/:id`
  -> `mw.authAdminApi`
  -> `api.posts.destroy`
  -> `models.Post.destroy({... require:true})`
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/posts/POST_ID HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/posts/POST_ID' \
  -X DELETE \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  能直接删除单篇文章，属于高价值内容破坏接口。
- 利用前提：
  需要后台权限。
- 现有防护：
  `mw.authAdminApi`。

## 5. 待验证点
- `models.Post.destroy()` 是否会同步清理关联 email、统计和 revisions，避免残留数据或不一致状态。
- integration token 是否具备单篇文章 destroy 权限。
- 删除已发送 newsletter 文章时的业务副作用与审计日志情况。

## 6. 结论
该接口实现上较直接，主要风险来自高破坏性能力仅由后台鉴权保护。在凭证泄露场景中，它是精确破坏内容的有效落点。
