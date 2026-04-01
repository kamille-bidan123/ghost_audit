# 接口审计报告

## 1. 审计入口
- 审计函数：`api.images.upload`
- 路由/URL：`POST /ghost/api/admin/images/upload`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):296
  - [ghost/core/core/server/api/endpoints/images.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/images.js):12
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 文件上传 | `file` | multipart/form-data | 图片文件 | 是 | 支持 `.jpg/.jpeg/.gif/.png/.svg/.svgz/.ico/.webp` |
| 文件名 | `frame.file.originalname` | 上传文件元数据 | string | 是 | 影响最终存储名，`_o` 后缀会被修整 |
| 文件内容 | `frame.file.path` | `multer` 临时文件 | bytes | 是 | 可能进入图片处理链 |
| 请求体 | `purpose` | form-data | string | 是 | 仅 `profile_image`/`icon` 触发额外尺寸检查 |
| 请求体 | `ref` | form-data | string | 是 | 原样回显到 JSON 响应 |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | `images POST` 在 integration token allowlist 中 |

## 3. 数据流分析

1. 路由定义位于 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):296，链路为：
   - `mw.authAdminApi`
   - `apiMw.upload.single('file')`
   - `apiMw.upload.validation({type: 'images'})`
   - `http(api.images.upload)`
2. `upload.single('file')` 在 [ghost/core/core/server/web/api/middleware/upload.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/middleware/upload.js) 使用 `multer({dest: os.tmpdir()})` 将文件先写入系统临时目录，未设置 `limits.fileSize`。
3. `upload.validation({type:'images'})` 在同文件中完成：
   - 文件存在性检查
   - 扩展名与 MIME 白名单检查
   - 对 `.svg/.svgz` 执行 `sanitizeSvg()`
4. API 输入校验位于 [ghost/core/core/server/api/endpoints/utils/validators/input/images.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/validators/input/images.js)：
   - 常规上传仅做 schema 校验
   - `purpose=profile_image` 时检查图片必须为正方形
   - `purpose=icon` 时检查图标尺寸与大小
   - 常规图片上传没有额外的统一大小上限检查
5. 控制器 [ghost/core/core/server/api/endpoints/images.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/images.js):12：
   - 获取 `images` 存储适配器
   - 对可缩放格式执行 `imageTransform.resizeFromPath()`
   - 先保存处理后的图片，再将原图以 `_o` 变种名保存
   - 不可缩放格式则直接 `store.save(frame.file)`
6. 本地存储默认经 [ghost/core/core/server/adapters/storage/LocalStorageBase.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/adapters/storage/LocalStorageBase.js):49 写入 `content/images/...`，并返回公开 URL。
7. 输出序列化位于 [ghost/core/core/server/api/endpoints/utils/serializers/output/images.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/images.js)，返回 `images[0].url` 与 `images[0].ref`。

## 4. 漏洞列表

### 漏洞 1: 缺少统一文件大小限制，存在超大图片/压缩炸弹导致的资源消耗风险
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  路由层 `multer` 未配置 `fileSize` 限制，常规图片上传路径也没有像 `files`/`media` 那样调用 `limitService`。攻击者可提交超大图片、畸形分辨率图片或解压比例极高的图片，迫使服务端在临时目录写盘，并在 `imageTransform.resizeFromPath()` 中进行高 CPU/高内存处理。
- 漏洞触发数据流：
  `POST /ghost/api/admin/images/upload` -> `multer` 将超大文件写入 `/tmp` -> `upload.validation()` 仅做类型校验 -> `api.images.upload` 调用 `imageTransform.resizeFromPath()` 或 `store.save()` -> 产生磁盘、CPU、内存消耗。
- 漏洞触发 URL 参数构造：
  ```http
  POST /ghost/api/admin/images/upload HTTP/1.1
  Host: target
  Content-Type: multipart/form-data; boundary=...

  --...
  Content-Disposition: form-data; name="file"; filename="huge.png"
  Content-Type: image/png

  [超大图片内容]
  --...
  ```
- 漏洞利用脚本或命令行：
  ```bash
  convert -size 30000x30000 xc:white /tmp/huge.png

  curl -s -X POST 'https://target/ghost/api/admin/images/upload' \
    -H 'Authorization: Ghost TOKEN' \
    -F 'file=@/tmp/huge.png;type=image/png'
  ```
- 影响：
  可导致临时目录写满、图片处理线程长时间占用，进而影响后台可用性。
- 利用前提：
  需要后台权限或 integration token。
- 现有防护：
  MIME/扩展名白名单；图片处理失败会抛 `BadRequestError`。
- 绕过/失败原因分析：
  该问题不依赖类型绕过，核心是尺寸和资源上限缺失。

### 漏洞 2: Integration token 可直接调用图片上传接口，放大恶意内容投递与存储滥用风险
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  [ghost/core/core/server/web/api/endpoints/admin/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):50 将 `images: ['POST']` 放入 integration token allowlist。只要 token 泄露，攻击者即可批量上传图片或 SVG 到同源静态目录。
- 漏洞触发数据流：
  `Authorization: Ghost <integration token>` -> `mw.authAdminApi` -> `tokenPermissionCheck` 放行 -> `upload.single()` -> `upload.validation({type:'images'})` -> `api.images.upload` -> `content/images/...`
- 漏洞触发 URL 参数构造：
  ```http
  POST /ghost/api/admin/images/upload HTTP/1.1
  Host: target
  Authorization: Ghost <integration-token>
  Content-Type: multipart/form-data
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X POST 'https://target/ghost/api/admin/images/upload' \
    -H 'Authorization: Ghost INTEGRATION_TOKEN' \
    -F 'file=@/tmp/pixel.png;type=image/png'
  ```
- 影响：
  泄露的 integration token 可被用于站点资源投递、磁盘消耗和恶意 SVG 托管尝试。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  仍需合法 token；SVG 会经过一次服务端清洗。
- 绕过/失败原因分析：
  这是权限模型带来的攻击面扩大，不需要额外绕过。

### 漏洞 3: `ref` 原样回显，存在下游管理端反射型 XSS 待验证点
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  输出序列化器会直接返回 `frame.data.ref`。若后台前端将该值插入 DOM 而未做编码，可能形成 DOM/反射型 XSS。
- 漏洞触发数据流：
  `form-data ref` -> `frame.data.ref` -> `serializers/output/images.js` -> JSON 响应 -> 后台前端消费。
- 漏洞触发 URL 参数构造：
  ```http
  POST /ghost/api/admin/images/upload HTTP/1.1
  Host: target
  Content-Type: multipart/form-data

  ref=<img src=x onerror=alert(1)>
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s -X POST 'https://target/ghost/api/admin/images/upload' \
    -H 'Authorization: Ghost TOKEN' \
    -F 'ref=<img src=x onerror=alert(1)>' \
    -F 'file=@/tmp/pixel.png;type=image/png'
  ```
- 影响：
  需要结合前端渲染链路确认；若未转义显示，可能污染管理端页面。
- 利用前提：
  需要存在未安全消费 `ref` 的前端代码。
- 现有防护：
  API 仅返回 JSON，本接口本身不直接生成 HTML。
- 绕过/失败原因分析：
  是否可利用取决于调用端 UI。

## 5. 待验证点
- 需要实际验证超大图片、畸形分辨率图片、解压炸弹样本对处理进程的影响。
- 需要验证经过 DOMPurify 清洗后的 SVG 在 Ghost 主题和管理端中的实际渲染方式。
- 需要确认后台前端是否会未转义展示 `ref`。

## 6. 结论
`POST /ghost/api/admin/images/upload` 的主问题不是类型白名单缺失，而是上传大小和资源处理成本控制不足。该接口已具备 SVG 清洗和扩展名/MIME 校验，但仍然暴露出明显的资源消耗面；同时 integration token 可调用，使得接口被滥用时的影响面更大。
