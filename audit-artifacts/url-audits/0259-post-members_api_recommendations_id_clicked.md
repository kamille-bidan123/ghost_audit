# 接口审计报告

## 1. 审计入口
- 审计函数：`api.recommendationsPublic.trackClicked`
- 路由/URL：`POST /members/api/recommendations/:id/clicked`
- 文件位置：[app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):142
- 认证要求：`middleware.loadMemberSession`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `frame.options.id` | 字符串 | 是 | recommendation 标识 |
| Cookie | 成员会话 | `middleware.loadMemberSession` | Cookie | 是 | 可有可无，本接口允许匿名 |
| 请求头 | `Origin` / `Referer` | 浏览器环境 | URL | 是 | 影响跨站调用上下文 |

## 3. 数据流分析
1. 路由定义位于 [app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):142：
   `membersApp.post('/api/recommendations/:id/clicked', middleware.loadMemberSession, http(api.recommendationsPublic.trackClicked));`
2. `middleware.loadMemberSession` 只负责尝试加载成员会话，不强制要求已登录。
3. endpoint 位于 [recommendations-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/recommendations-public.js)：
   - 声明必填 `options.id`
   - 调用 `recommendations.controller.trackClicked(frame)`
4. `RecommendationController.trackClicked()` 位于 [recommendation-controller.ts](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/recommendations/service/recommendation-controller.ts)：
   - 用 `#optionalAuthMember(frame)` 读取成员身份
   - 未登录时返回 `null`
   - 取路径参数 `id`
   - 调用 `service.trackClicked({id, memberId: member?.id})`
5. `RecommendationService.trackClicked()` 位于 [recommendation-service.ts](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/recommendations/service/recommendation-service.ts)：
   - 创建 `ClickEvent`
   - 直接写入 `clickEventRepository.save(clickEvent)`
6. 该请求路径中不涉及 `externalRequest`、`oembed`、webmention、webhook 或第三方回调。
7. 因此这个接口不是外联抓取面，而是一个公开可达的 recommendation 点击计数入口。

## 4. 漏洞列表

### 漏洞 1: 接口允许匿名调用，容易被脚本批量刷点击事件
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口只加载成员会话，不要求已登录，且控制器会接受 `memberId = null` 的匿名点击。于是任意外部脚本都可以对任意 `recommendation id` 重复发送请求，制造虚假的点击统计。对于依赖 recommendation 点击量进行排序、展示或运营判断的场景，这属于明显的数据完整性风险。
- 漏洞触发数据流：
  `POST /members/api/recommendations/:id/clicked` -> `loadMemberSession` -> `RecommendationController.trackClicked()` -> `#optionalAuthMember()` 返回 `null` -> `RecommendationService.trackClicked()` -> `clickEventRepository.save()`
- 漏洞触发 URL 参数构造：
```http
POST /members/api/recommendations/<id>/clicked HTTP/1.1
Host: example.com
```
- 漏洞利用脚本或命令行：
```bash
for i in $(seq 1 100); do
  curl -s -X POST \
    https://example.com/members/api/recommendations/<id>/clicked >/dev/null &
done
wait
```
- 影响：
  recommendation 点击数可被低成本污染，影响排序、分析与运营判断。
- 利用前提：
  只需要知道或枚举 recommendation `id`。
- 现有防护：
  当前代码路径中未看到强制登录、签名、nonce 或速率限制。
- 绕过/失败原因分析：
  若上层网关存在限流可部分缓解，但接口设计本身接受匿名事件。

### 漏洞 2: 未看到对 recommendation 是否存在的校验，可能放大无效事件写入
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  从已审代码看，`trackClicked()` 直接把 `id` 交给 `ClickEvent.create` 和 repository 保存，没有在当前调用链中先读取 recommendation 是否存在。若底层仓储层也不校验，攻击者可以向任意伪造 `id` 发送点击事件，造成无效数据堆积或统计噪音。
- 漏洞触发数据流：
  可控 `id` -> `RecommendationController.trackClicked()` -> `RecommendationService.trackClicked()` -> `clickEventRepository.save()`
- 漏洞触发 URL 参数构造：
```http
POST /members/api/recommendations/not-a-real-id/clicked HTTP/1.1
Host: example.com
```
- 漏洞利用脚本或命令行：
```bash
curl -X POST \
  https://example.com/members/api/recommendations/not-a-real-id/clicked
```
- 影响：
  主要是数据完整性和潜在存储消耗风险。
- 利用前提：
  公开可达即可。
- 现有防护：
  当前已审路径未体现。
- 绕过/失败原因分析：
  如果 `ClickEvent.create` 或 repository.save 有外键/结构校验，则风险会下降。

## 5. 待验证点
- 需要检查 `ClickEvent.create` 和 `clickEventRepository` 的实现，确认是否验证 recommendation 存在性。
- 需要验证生产环境是否对 `/members/api/recommendations/:id/clicked` 做了速率限制。
- 需要确认 recommendation `id` 是否容易被公开 API 枚举得到。

## 6. 结论
这个接口不涉及外联请求，但它是一个公开的点击统计写入口，最现实的问题是匿名刷量与事件完整性。安全重点不在 SSRF，而在反滥用和计数可信度。
