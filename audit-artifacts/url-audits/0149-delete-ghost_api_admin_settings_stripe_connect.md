# 接口审计报告

## 1. 审计入口
- 审计函数：`api.settings.disconnectStripeConnectIntegration`
- 路由/URL：`DELETE /ghost/api/admin/settings/stripe/connect`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:90`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理鉴权链 | `Ghost <jwt>` | 是 | token 或 session |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由定义于 `routes.js:90`：`router.del('/settings/stripe/connect', mw.authAdminApi, http(api.settings.disconnectStripeConnectIntegration))`。
2. endpoint 见 `settings.js`：
   - 先查询 `membersService.api.memberBREADService.browse({limit:0, filter:'status:paid'})`
   - 若存在付费会员，抛 `BadRequestError`
   - 否则调用 `stripeService.disconnect()`
   - 然后将多项 Stripe Connect 设置清空，包括：
     - `stripe_connect_secret_key`
     - `members_stripe_webhook_secret`
     - 其他 Stripe Connect 相关字段
3. 这是一个高敏支付断连接口，会直接影响付费链路和 webhook 配置。

## 4. 漏洞列表

### 漏洞 1: 高敏支付断连能力，若 staff token 可调用会产生显著业务破坏面
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  路由层未对 staff token 显式阻断，而接口会直接断开 Stripe Connect、清空 webhook secret 与支付 key。若较低权限后台主体可调用，将构成高影响业务中断面。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/settings/stripe/connect` -> `mw.authAdminApi` -> `api.settings.disconnectStripeConnectIntegration` -> `stripeService.disconnect()` -> 清空 Stripe 相关设置
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/settings/stripe/connect HTTP/1.1
Host: target
Authorization: Ghost <staff-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X DELETE \
  -H 'Authorization: Ghost <staff-token>' \
  https://target/ghost/api/admin/settings/stripe/connect
```
- 影响：
  中断支付与订阅相关能力。
- 利用前提：
  需要后台身份，且站点当前没有 active paid subscriptions。
- 现有防护：
  检查付费会员是否存在。
- 绕过/失败原因分析：
  运行态是否允许 staff 访问需要验证。

## 5. 待验证点
- staff token 是否真的能调用。
- `stripeService.disconnect()` 是否还会与外部 Stripe 端做更多操作。

## 6. 结论
该接口是典型高敏运维能力入口，风险主要在角色边界与业务中断影响。
