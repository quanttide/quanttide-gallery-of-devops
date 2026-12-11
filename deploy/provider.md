# provider

provider 是 Go 单二进制、跑在阿里云 FC、数据落 OSS 的那一层。部署出的问题几乎都不在代码里，而在三处仓外的接线：镜像格式、FC 与网关资源、镜像 tag 的不可变性。

## 规则

- 镜像构建必须关掉 provenance 与 sbom：`docker/build-push-action` 默认给镜像加 attestation manifest，平台字段是 `unknown/unknown`，FC 3.0 的镜像优化器直接拒收。
- 镜像 tag 必须不可变，用 `<版本>-<短commit>`；FC 对同一个 tag 串不重拉镜像，同版本重发会停在老镜像上。
- 网关路由**按方法逐条建**。代码里加了 `PUT /x`，网关上没有对应映射时，线上返回的是 `x-ca-error-code: I404NF`、body 为空——请求连服务都到不了，看起来像服务端坏了。
- FC 函数与 API 网关多数仓**不在 terraform 里**（terraform 只声明 OSS 桶、ACL、DNS）。`terraform apply` 不是「把服务发上线」，只是把桶和域名对齐。
- 版本号放 `internal/version`，发布时同步改；再配一条 `GET /version` 路由，线上才查得到自己在跑哪一版。
- 发布凭证用 org 级 secrets，别自创别名：`ALIYUN_ACCESS_KEY_ID`、`ALIYUN_ACCESS_KEY_SECRET`、`ALIYUN_ACR_REGISTRY`、`ALIYUN_ACR_USERNAME`、`ALIYUN_ACR_PASSWORD`、`DOCKERHUB_USERNAME`、`DOCKERHUB_PASSWORD`；`ACR_NAMESPACE` 直接写组织名。
- 镜像走双通道（Docker Hub + 阿里云 ACR）：FC 中国区拉不到 Docker Hub，部署只认同地域 ACR 那份。

## 工作流

### 1. 先确认发布路径存在

打 `provider/v*` 标签之前，确认 `.github/workflows/deploy-provider.yml` 在仓里。历史上确实有仓一个 provider 标签都没接过流水线（十个 `provider/v*` 标签打上去只留了个记号），全靠本地构建加云上手工更新。

### 2. 质量门禁

`go vet ./...` 与 `go test ./...` 跑在 `src/provider` 下，红了就停，别让不合格的镜像进 ACR。

### 3. 构建并双通道推送

`provenance: false`、`sbom: false`，tag 用 `${GITHUB_REF_NAME#provider/}` 得到版本号，再叠一个 `<版本>-<短commit>`。

### 4. 更新 FC 函数

能走 terraform apply 的前提是 FC 与网关资源在 state 里；不在就先手工更新函数镜像，或在把资源 import 进 state 之前别指望 apply 生效。

### 5. 网关上补齐新方法的路由

服务端加了新方法（写接口、`/version` 之类），网关要同步建：以同路径已有的 API 为模板取定义，只改方法与名称，`create-api` 建完 `deploy-api` 发到 `RELEASE`，再 `describe-api` 回读 `DeployedStatus: DEPLOYED`。

### 6. 回读三处，不要凭部署日志收工

`GET /healthz` 应 200；`GET /version` 应返回与 `internal/version` 一致的版本；新加的写方法**期望 401 或身份校验错误，而不是 `I404NF`**——401 说明请求到了服务，`I404NF` 说明网关还没放行。

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| FC 报 `ImageOptimizingFailed: platform of image is unknown/unknown` | 构建默认带 provenance/sbom attestation | 构建步骤显式 `provenance: false`、`sbom: false` |
| 同版本重发后 `/version` 还是老版本 | FC 对同一镜像 tag 串不重拉 | 另推 `<版本>-<短commit>` 不可变 tag，函数镜像串随之变 |
| 线上写方法返回 `x-ca-error-code: I404NF`、body 为空 | 网关没有该方法的 API 映射，请求未到服务 | 在同一分组下按同路径建对应方法的 API 并 `deploy-api` 到 `RELEASE` |
| 有 tag 却没有任何流水线运行 | 仓里没有 `deploy-provider.yml` | 先补 workflow；补之前发布只能手工做，且容易漏步 |
| 构建产物自称的版本与 tag 不一致 | 手工发版漏改 `internal/version` | 版本号随发布同步，并加 `/version` 路由便于线上核对 |
| `terraform apply` 成功但服务端行为没变 | FC 函数与网关资源不在 state 里，apply 只管了桶与 DNS | 手工更新函数，或先 import 资源再谈 apply |
| 容器启动即退出，日志报存储初始化失败 | store 只带 `file` 驱动，路径落在只读目录 | 生产走 `oss` 驱动，`Config.Path` 传桶名，不碰容器文件系统 |
| 实例回收后记录全没 | 数据写在容器 `/tmp`，实例一回收即清空 | 初始化就把对象存储驱动写完，生产 `STORE_DRIVER=oss` |
| 改了内容要发新版本才生效 | 内容用 `go:embed` 编进了二进制 | 要热更改走对象存储源；改内容 = 传对象，不发镜像 |
