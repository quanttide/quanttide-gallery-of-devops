# provider

provider 是 Go 单二进制、跑在阿里云 FC、数据落 OSS 的那一层。这篇文章只讲**研发自动化这一侧**：制品怎么出、什么时候发、版本与标签怎么对齐。函数形态、网关路由、资源在不在 terraform 里这类平台侧的问题，归基础设施案例集（`quanttide-infra` 的 `compute/function-compute.md` 与 `network/api-gateway.md`）。

## 规则

- 镜像构建必须关掉 provenance 与 sbom：`docker/build-push-action` 默认给镜像加 attestation manifest，平台字段是 `unknown/unknown`，FC 3.0 的镜像优化器直接拒收。
- 镜像 tag 必须不可变，用 `<版本>-<短commit>`；FC 对同一个 tag 串不重拉镜像，同版本重发会停在老镜像上。
- 发版之前先确认**平台的运行形态和路由都已就位**：函数是代码包还是镜像、网关有没有这条方法。这两件属基础设施侧，判据见 `quanttide-infra` 的 `compute/function-compute.md` 与 `network/api-gateway.md`；自动化这边不为它们做假设。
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

### 4. 更新函数

函数形态决定这一步怎么做：代码包 + 自定义运行时用 `update-function --code zipFile=...`，容器镜像才谈 ACR 与 `terraform apply`。做法与判据见 `quanttide-infra` 的 `compute/function-compute.md`。

### 5. 补齐网关侧的新方法

服务端加了写接口或 `/version`，网关要同步建映射并发布，否则线上只会回 `I404NF`。步骤见 `quanttide-infra` 的 `network/api-gateway.md`。

### 6. 回读三处，不要凭部署日志收工

`GET /healthz` 应 200；`GET /version` 应返回与 `internal/version` 一致的版本；新加的写方法**期望 401 或身份校验错误，而不是 `I404NF`**——401 说明请求到了服务，`I404NF` 说明网关还没放行。

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| FC 报 `ImageOptimizingFailed: platform of image is unknown/unknown` | 构建默认带 provenance/sbom attestation | 构建步骤显式 `provenance: false`、`sbom: false` |
| 同版本重发后 `/version` 还是老版本 | FC 对同一镜像 tag 串不重拉 | 另推 `<版本>-<短commit>` 不可变 tag，函数镜像串随之变 |
| 线上写方法返回 `I404NF`，或 `terraform apply` 后服务端行为没变 | 平台侧没就位：网关缺该方法的映射，或函数资源不在 state 里 | 属基础设施侧，见 `quanttide-infra` 的 `network/api-gateway.md` 与 `compute/function-compute.md` |
| 有 tag 却没有任何流水线运行 | 仓里没有 `deploy-provider.yml` | 先补 workflow；补之前发布只能手工做，且容易漏步 |
| 构建产物自称的版本与 tag 不一致 | 手工发版漏改 `internal/version` | 版本号随发布同步，并加 `/version` 路由便于线上核对 |
| 容器启动即退出，日志报存储初始化失败 | store 只带 `file` 驱动，路径落在只读目录 | 生产走 `oss` 驱动，`Config.Path` 传桶名，不碰容器文件系统 |
| 实例回收后记录全没 | 数据写在容器 `/tmp`，实例一回收即清空 | 初始化就把对象存储驱动写完，生产 `STORE_DRIVER=oss` |
| 改了内容要发新版本才生效 | 内容用 `go:embed` 编进了二进制 | 要热更改走对象存储源；改内容 = 传对象，不发镜像 |
