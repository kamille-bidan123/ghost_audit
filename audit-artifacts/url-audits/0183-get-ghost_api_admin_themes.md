# 接口审计报告

## 1. 审计入口
- 审计函数：`api.themes.browse`
- 路由/URL：`GET /ghost/api/admin/themes`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):203
  - [ghost/core/core/server/api/endpoints/themes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/themes.js):13
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 对 `themes` 不允许 `GET` |

## 3. 数据流分析

1. 路由定义位于 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):203，链路为：
   - `mw.authAdminApi`
   - `http(api.themes.browse)`
2. 控制器 [ghost/core/core/server/api/endpoints/themes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/themes.js):13 直接调用 `themeService.api.getJSON()`。
3. `themeService.api.getJSON()` 实现在 [ghost/core/core/server/services/themes/to-json.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/themes/to-json.js)：
   - 从 `themeList.getAll()` 获取所有已安装主题
   - 使用 `packageJSON.filter()` 提取主题 `package.json` 元数据
   - 标记当前 `active_theme`
   - 若活动主题存在并已加载，会附加 `bridge.getActiveTheme().customTemplates`
4. 因为这里是 `browse` 而非 `readActive`，默认不会附带 gscan warnings/errors，但会返回所有已安装主题的元数据集合。
5. 权限边界上，[ghost/core/core/server/web/api/endpoints/admin/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js) 中 integration token 仅允许 `themes: ['POST', 'PUT']`，因此该 `GET` 接口不能被 integration token 直接调用。

## 4. 漏洞列表

### 漏洞 1: 主题枚举接口暴露完整安装主题清单和活动主题模板信息，存在实现情报泄露风险
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  接口会返回所有已安装主题的元数据，并为当前活动主题附加 `customTemplates`。这会向拥有后台访问权的低权限操作者暴露站点的主题实现面貌、模板命名和主题资产情况，有利于后续针对性攻击或供应链枚举。
- 漏洞触发数据流：
  `GET /ghost/api/admin/themes` -> `themeList.getAll()` -> `packageJSON.filter()` -> 若活动主题已加载则附加 `customTemplates` -> JSON 响应。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/themes HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/themes' \
    -H 'Authorization: Ghost STAFF_TOKEN'
  ```
- 影响：
  泄露活动主题名称、自定义模板名和已安装主题集合，便于攻击者缩小模板审计与供应链攻击范围。
- 利用前提：
  需要后台会话或 staff token。
- 现有防护：
  integration token 不能调用该 `GET`。
- 绕过/失败原因分析：
  这是枚举面暴露问题，不依赖绕过。

### 漏洞 2: 主题元数据通常包含版本与作者信息，便于进行针对性已知漏洞匹配
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `packageJSON.filter()` 的输出通常包含来自主题 `package.json` 的识别信息。即便没有直接返回主题 ZIP，也足以让攻击者把站点关联到特定主题版本、作者或分发来源，从而匹配公开漏洞或供应链事件。
- 漏洞触发数据流：
  `themeList.getAll()` -> `packageJSON.filter()` -> 主题元数据返回给调用方。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/themes HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/themes' \
    -H 'Authorization: Ghost TOKEN' \
    | jq '.themes[]'
  ```
- 影响：
  降低攻击者识别目标主题实现的成本。
- 利用前提：
  需要接口访问权限。
- 现有防护：
  无额外脱敏。
- 绕过/失败原因分析：
  属于信息最小化不足。

### 漏洞 3: 主题列表接口缺少显式审计/最小化控制，难以及时发现横向枚举行为
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  该接口成本低、返回信息密度高，但在当前代码路径中未看到专门的访问限制或审计增强。如果攻击者已进入后台低权限账户，可静默完成主题与模板枚举。
- 漏洞触发数据流：
  重复访问 `GET /themes` -> `themeService.api.getJSON()` -> 枚举结果返回。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/themes HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  watch -n 2 "curl -s 'https://target/ghost/api/admin/themes' -H 'Authorization: Ghost TOKEN' | sha256sum"
  ```
- 影响：
  便于持续跟踪主题安装、切换和模板变化。
- 利用前提：
  需要后台访问权限。
- 现有防护：
  需要认证。
- 绕过/失败原因分析：
  需要结合日志与部署侧审计能力验证。

## 5. 待验证点
- 需要实际抓取响应字段，确认 `packageJSON.filter()` 暴露的具体元数据集合。
- 需要确认不同 staff 角色是否都能访问该接口。
- 需要结合主题漏洞情报库评估版本暴露的现实攻击价值。

## 6. 结论
`GET /ghost/api/admin/themes` 不是高危实现缺陷接口，但它是高价值的实现情报源。主题清单、活动主题和自定义模板信息都会帮助攻击者缩小后续审计与利用范围，应按“低危但高情报价值接口”看待。
