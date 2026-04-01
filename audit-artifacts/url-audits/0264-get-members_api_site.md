# 接口审计报告

## 1. 审计入口
- 审计函数：`api.site.read`
- 路由/URL：`GET /members/api/site`
- 文件位置：
  - [ghost/core/core/server/web/members/app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):148
  - [ghost/core/core/server/api/endpoints/site.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/site.js):6
  - [ghost/core/core/server/api/endpoints/utils/serializers/output/site.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/site.js):4
- 认证要求：无

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求上下文 | 无显式参数 | HTTP request | none | 否 | 公开接口 |
| 站点配置 | `publicConfig.site` | service | object | 否 | 输出公共站点信息 |

## 3. 数据流分析

1. 路由公开暴露，且 members app 全局开启 CORS。
2. `api.site.read` 直接返回 `publicConfig.site`。
3. 输出序列化器把以下字段写入响应：
   - `title`, `description`, `logo`, `icon`, `cover_image`, `accent_color`
   - `locale`, `url`, `version`, `allow_external_signup`
   - `sentry_dsn`, `sentry_env`, `site_uuid`
4. 返回格式为 `{site: {...}}`。

## 4. 漏洞列表

### 漏洞 1: 公开暴露 `version` 与 `site_uuid`，便于指纹识别和定向漏洞匹配
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  攻击者可直接读取精确版本和站点唯一标识，用于批量资产归类、漏洞版本匹配和跨来源数据关联。
- 漏洞触发数据流：
  匿名请求 -> `publicConfig.site` -> serializer -> `version/site_uuid`。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/site HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/members/api/site' | jq '.site.version, .site.site_uuid'
  ```
- 影响：
  降低攻击者资产识别成本，提高漏洞扫描命中率。

### 漏洞 2: 公开暴露 `sentry_dsn` 和 `sentry_env`，增加遥测基础设施暴露面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  尽管 DSN 不一定是完全秘密，但公开输出会帮助攻击者识别错误上报项目、环境名称和监控基础设施，为后续噪声注入、事件污染或环境识别提供线索。
- 漏洞触发数据流：
  `publicConfig.site` -> serializer -> `sentry_dsn/sentry_env`。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/site
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/members/api/site' | jq '.site.sentry_dsn, .site.sentry_env'
  ```
- 影响：
  会暴露监控项目配置，增加前端遥测链路的情报泄露。

### 漏洞 3: 公开返回 `allow_external_signup`，便于自动化枚举站点注册策略
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  该字段会告诉外部系统当前站点是否允许外部注册。虽然设计上用于集成，但也让攻击者更易筛选可直接发动 members 攻击面的目标。
- 漏洞触发数据流：
  `publicConfig.site` -> `allow_external_signup` -> 外部枚举工具。
- 漏洞触发 URL 参数构造：
  ```http
  GET /members/api/site
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/members/api/site' | jq '.site.allow_external_signup'
  ```

## 5. 待验证点
- 需要确认 `publicConfig.site` 是否会在不同部署模式下携带更多字段。
- 需要评估前端是否确实需要公开 `sentry_dsn` 和 `version`。

## 6. 结论
`GET /members/api/site` 不是写面，但它是一个公开的信息聚合接口。最值得关注的是版本、站点唯一标识和 Sentry 配置暴露，它们会显著降低外部攻击者的情报收集成本。
