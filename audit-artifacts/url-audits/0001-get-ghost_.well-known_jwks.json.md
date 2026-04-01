# 接口审计报告

## 1. 审计入口
- 审计函数：`jwksMiddleware`
- 路由/URL：`GET /ghost/.well-known/jwks.json`
- 文件位置：
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/parent/backend.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/well-known.js`
- 认证要求：无认证，公开访问

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| HTTP 请求路径 | 无 | URL path | 固定路径 | 否 | 仅命中固定路由 |
| HTTP 请求头 | 通用请求头 | Express `req.headers` | 字符串 | 是 | 该处理函数未使用 |

## 3. 数据流分析
1. 请求首先进入 `/ghost` 后端挂载点，定义在 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/parent/backend.js`，其中 `backendApp.lazyUse('/ghost/.well-known', require('../well-known'));` 将请求分派到 well-known 应用。
2. `setupWellKnownApp()` 在 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/well-known.js` 初始化应用，并在模块加载阶段读取 `settings-cache` 中的 `ghost_private_key`，通过 `node-jose` 创建 `JWK` keyStore。
3. 路由 `wellKnownApp.get('/jwks.json', cache, async function jwksMiddleware(req, res) { ... })` 匹配后，先经过 `cacheControl('public', {maxAge: config.get('caching:wellKnown:maxAge')})` 中间件。
4. `jwksMiddleware` 调用内部闭包 `getSafePublicJWKS()`，其本质是 `await keyStoreReady; return keyStore.toJSON();`。这里从私钥对象派生公开 JWK 集。
5. 返回数据经过 `.map()` 显式裁剪，只保留 `e`、`kid`、`kty`、`n`，并硬编码 `use: 'sig'`。未将私钥参数直接输出。
6. 最终输出 `res.json({keys})`，无数据库写入、无文件写入、无外部请求、无模板渲染、无重定向。
7. 该接口的敏感操作点只有一个：从站点私钥生成公开 JWKS 并公开返回。其设计目的显然是向外提供验签公钥。

## 4. 漏洞列表

### 漏洞 1: JWKS 公开暴露被误判为私钥泄露
- 结论：不存在
- 漏洞等级：低
- 漏洞原理：JWKS 接口天然用于公开验签公钥。如果实现错误地将私钥参数如 `d`、`p`、`q`、`dp`、`dq`、`qi` 一并输出，才会构成高危密钥泄露。
- 漏洞触发数据流：`settings.get('ghost_private_key') -> jose.JWK.createKeyStore().add(...) -> keyStore.toJSON() -> 仅提取 {e,kid,kty,n,use}`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/.well-known/jwks.json HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -i https://target/ghost/.well-known/jwks.json
```
- 影响：当前实现仅公开公钥，不构成私钥泄露。
- 利用前提：需要实现错误地暴露私钥字段。
- 现有防护：返回前对 JWK 字段做显式白名单裁剪。
- 绕过/失败原因分析：从当前代码看，私钥字段未进入响应体。

### 漏洞 2: 公钥轮换或缓存失配导致的可用性问题
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：该接口在模块初始化时就读取私钥并构建 `keyStoreReady`。如果运行时私钥被替换而进程不重启，理论上 JWKS 可能与最新签发密钥不同步，导致验签问题。
- 漏洞触发数据流：进程启动时 `settings-cache` 读取一次 `ghost_private_key` -> 后续请求复用已构造 keyStore。
- 漏洞触发 URL 参数构造：无特殊参数，正常请求即可观察旧 key 是否持续返回。
- 漏洞利用脚本或命令行：
```bash
curl -s https://target/ghost/.well-known/jwks.json | jq .
```
- 影响：更偏向可用性/运维一致性问题，不是直接安全突破。
- 利用前提：运行时存在密钥更新且未重建 keyStore。
- 现有防护：未见热更新逻辑。
- 绕过/失败原因分析：需结合密钥轮换机制和部署方式验证。

## 5. 待验证点
- `ghost_private_key` 的生命周期和轮换方式是否要求重启进程。
- 站点是否对 JWKS 响应施加额外缓存层，可能导致旧 key 长时间存留。

## 6. 结论
该接口是标准公开 JWKS 端点。从当前实现看，返回字段被显式裁剪为公开密钥字段，未发现直接敏感信息泄露或可利用输入点。主要需要关注的是密钥轮换与缓存一致性，而不是传统注入类漏洞。
