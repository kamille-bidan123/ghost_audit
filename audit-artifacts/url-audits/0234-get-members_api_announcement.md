# 接口审计报告

## 1. 审计入口
- 审计函数：`api.announcements.browse`
- 路由/URL：`GET /members/api/announcement`
- 文件位置：`ghost/core/core/server/web/announcement/routes.js`
- 认证要求：members app 上下文；依赖 member session 决定公告可见性

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Cookie | 成员 session | `loadMemberSession` 上下文 | Session Cookie | 是 | 决定 member.status |
| Header | `Origin` | Header | URL | 是 | members app 全局 CORS 场景 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/announcement/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/announcement/routes.js):12 注册为 `GET /members/api/announcement`。
2. announcement router 仅设置 `cacheControl('private')`，未单独要求认证。
3. endpoint 位于 [ghost/core/core/server/api/endpoints/announcements.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/announcements.js):5：
   - `permissions: true`
   - 调用 `announcementBarSettings.getAnnouncementSettings(frame.options.context?.member)`
4. `getAnnouncementSettings(member)` 位于 [ghost/core/core/server/services/announcement-bar-service/announcement-bar-settings.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/announcement-bar-service/announcement-bar-settings.js):22：
   - 读取 `announcement_content`、`announcement_visibility`、`announcement_background`
   - 根据 `member` 是否存在及 `member.status` 决定是否返回 announcement
   - `visitors` 命中匿名用户
   - `free_members` 命中 `member.status === 'free'`
   - `paid_members` 命中任意非 free 已登录成员
5. 返回值只包含 `{announcement, announcement_background}`，不直接回传完整 visibility 配置。

## 4. 漏洞列表

### 漏洞 1: 公告可见性完全依赖 member session 上下文，存在待验证的会话混淆/缓存边界风险
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  公告内容是否返回完全取决于 `frame.options.context.member`。当前路由设置了 `private` 缓存，但未在本层看到额外的 `Vary` 或身份绑定逻辑。若前置代理、CDN 或自定义缓存错误处理 members API，可能导致访客/免费/付费用户之间看到不属于自己的公告内容。
- 漏洞触发数据流：
  `GET /members/api/announcement`
  -> `api.announcements.browse`
  -> `announcementBarSettings.getAnnouncementSettings(member)`
  -> 根据 `member.status` 返回不同公告
- 漏洞触发 URL 参数构造：
```http
GET /members/api/announcement HTTP/1.1
Host: target
Cookie: members-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/members/api/announcement' \
  -H 'Cookie: MEMBERS_SESSION=REDACTED'
```
- 影响：
  若缓存或会话边界出错，可能泄露面向特定人群的公告内容。
- 利用前提：
  需要结合错误缓存配置或会话混淆。
- 现有防护：
  路由显式设置 `Cache-Control: private`。

## 5. 待验证点
- members app 是否在 announcement 路由前统一加载 member session 上下文。
- 代理/CDN 是否正确遵守 `private` 缓存语义。
- 非 free 的所有登录成员都会被视为 `paid_members`，是否符合产品预期。

## 6. 结论
该接口未见直接高危实现问题，风险点主要在成员上下文与缓存边界。如果部署层缓存处理不当，公告可见性可能被打破。
