# Provider 初始化

provider 是应用侧的数据面服务：Go 单个二进制，容器部署到阿里云 FC，只做资源存取与内容下发。全仓 33 个 Go provider 是同一套骨架的三种落地——平铺 handler 包、业务域分片、纯骨架，新建照下面的落位走，老仓只报不改。

## 命名

| 位置 | 命名 | 例子 |
|------|------|------|
| 目录 | 固定 `src/provider` | `src/provider` |
| Go module | `github.com/quanttide/<应用>-provider` | `qtdata-provider` |
| 二进制 | `<应用>-server` | `qtdata-server` |
| 镜像 | `<应用>-provider` | `quanttide/qtdata-provider` |
| 环境变量前缀 | `<应用>_` | `QTDATA_ADDR`、`QTCLASS_API_BASE_URL` |
| 状态键 | `<应用>/terraform.tfstate` | — |
| FC 函数名 | `<应用>-<环境>`（`locals.app_name_prefix`） | `qtdata-prod` |
| 发布标签 | `provider/*`（如 `provider/v0.2.1`） | — |

module 名主流是 `github.com/quanttide/<应用>-provider`（20），另有 `github.com/quanttide/<应用>/provider` 或 `<应用>/src/provider`（11）与裸 `github.com/quanttide/<应用>`（2）两种写法；前缀必须与运行时环境变量前缀一致（`qtdata-provider` 配 `QTDATA_*`），不一致时分不出这个服务该读哪组变量。

产物名与镜像名现状不统一：21 个有 Dockerfile 的仓里，产物叫 `<应用>-server` 的 8 个、`provider-server` 6 个、`server` 2 个、领域短名（`course-server`、`human-server`）5 个；镜像按 `<应用>-provider`，但 `qtcloud-finance` 写成了 `qtcloud-qtcloud-finance-provider`（前缀叠了两次，ACR 仓库已按这个名字建好）。新仓一律 `<应用>-server` / `<应用>-provider`。

## 规则

- 落位固定 `src/provider/`，与 `src/studio`、`src/lite` 等并列
- 配置只走 `internal/config`：默认值写在 `Load` 里 → 可选 JSON 文件（`CONFIG_PATH`，3/33 有）→ 环境变量逐项覆盖；环境变量前缀 `<应用>_`
- 每项配置给默认值，只有「不给就起不来」的必需项例外（内容源、镜像地址、OSS 凭证），缺了让进程启动失败，不给空默认
- 持久化只经 `internal/store`：`Store` 接口 + `Config{Driver, Path}` + `New` 按驱动分发；`file` 为默认驱动，生产换对象存储
- `Config.Path` 的语义随驱动变：`file` 是本地路径，对象存储是桶名
- 读接口一律返回 `error`：对象存储会失联，「读不到」不能伪装成「0 条」
- 路由用 `net/http` ServeMux 的「方法 + 路径」模式（Go 1.22+）；领域资源 CRUD 路径 `/api/v1/<app>/<collection>`，五个动作共用一套泛型处理函数
- 健康检查端点必须留（13/33 用 `GET /healthz`，12/33 用 `GET /health`，二选一别混用，8 个还没留）
- 日志用 `slog`，格式可选 text / json，容器里用 json（8/33 已换，其余还是 `log`）
- `main` 的装配顺序固定：`config.Load` → 日志 → `store.New` → `buildRouter` → `http.Server` → 信号监听优雅关闭（8/33 有，10 秒超时）
- `Dockerfile` 多阶段：`golang:1.26-alpine` 构建（`GOPROXY=https://goproxy.cn,direct`、`CGO_ENABLED=0`、`-trimpath -ldflags="-s -w"`），`alpine:3.20` 运行，非 root 用户，`EXPOSE` 与默认监听端口一致（主流 8080）
- 依赖非标准库时，构建阶段必须 `GOPRIVATE=github.com/quanttide/*` 并在构建镜像里装 `git`；纯标准库的 provider（13/33）连 `go.sum` 都不需要
- 版本号放 `internal/version/version.go` 的 `var Version`，发版时改（5/33 有）；CHANGELOG 一节对一个 `provider/v*` 标签
- 要下发内容的仓（33 个里只有 5 个有 `/content` 路由）两条路选一条：`go:embed` 进二进制（改内容 = 发一版，4 个），或运行时读对象存储（改内容 = 传对象，一分钟内生效）；载荷带 `version` 字段让客户端判断能否渲染

## 目录落位

平铺 handler 包（18/33，`internal/api` 7 个、`internal/handler` 11 个）：

```text
src/provider/
├── cmd/server/main.go          装配与优雅关闭
├── internal/
│   ├── config/config.go        默认值 + 可选 JSON + 环境变量覆盖
│   ├── store/                  Store 接口、Config{Driver,Path}、New 分发、file / oss 驱动
│   ├── api/ 或 handler/        路由注册与处理函数
│   ├── content/                内容数据与读取面（可选）
│   ├── middleware/             CORS（4/33）
│   └── version/version.go      var Version（5/33）
├── Dockerfile
├── go.mod
├── README.md                   资源与路由表 + 结构 + 启动 + 验证
├── CHANGELOG.md
└── docs/                       user-guide / api-references / dev-guide（15/33）
```

业务域分片（6/33：`internal/<域>/{model,handler,service,repository}`，qtcloud-delib / qtcloud-crowd 一类）：一个领域一个目录，路由与存储按域收在域内，适合资源种类多的服务。

纯骨架（9/33，qtcloud-business / qtcloud 一类）：只有 `cmd/server/main.go` + `internal/config`，先立服务边界，接口按需立项后挂载。

## 工作流

### 1. 建 module 与目录

```bash
mkdir -p src/provider/{cmd/server,internal/{config,store,middleware}}
cd src/provider && go mod init github.com/quanttide/<app>-provider
```

### 2. 写 config

```go
func Load() *Config {
	return &Config{
		Addr:          getEnv("<APP>_ADDR", ":8080"),
		APIBaseURL:    getEnv("<APP>_API_BASE_URL", "<API 网关基址>"),
		StoreDriver:   getEnv("<APP>_STORE_DRIVER", "file"),
		StorePath:     getEnv("<APP>_STORE_PATH", "enrollments.json"),
		ContentBucket: getEnv("<APP>_CONTENT_BUCKET", ""),
	}
}
```

需要 JSON 文件入口时，在默认值之后、环境变量之前插一段 `os.ReadFile(path)` + `json.Unmarshal`，三段式顺序不变。

### 3. 写 store 接口与 file 驱动

先定读写契约（方法数按领域，别提前抽象），再写 `Config{Driver, Path}` 与 `New` 的 `switch`；`file` 驱动落地后测试即可跑，对象存储驱动等上线前补。

### 4. 挂路由

```go
mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, _ *http.Request) {
	w.WriteHeader(http.StatusOK)
})

mux.HandleFunc("GET /api/v1/<app>/<collection>", h.list)
mux.HandleFunc("POST /api/v1/<app>/<collection>", h.create)
mux.HandleFunc("GET /api/v1/<app>/<collection>/{id}", h.get)
mux.HandleFunc("PUT /api/v1/<app>/<collection>/{id}", h.update)
mux.HandleFunc("DELETE /api/v1/<app>/<collection>/{id}", h.delete)
```

错误响应统一 `{"error":{"code","message"}}`，成功统一 `WriteJSON`——客户端按一种形状解析。

### 5. 装配 main

```go
cfg := config.Load()
st, err := store.New(store.Config{Driver: cfg.StoreDriver, Path: cfg.StorePath})
if err != nil {
	log.Fatalf("store: %v", err)   // 存储起不来就别起，别带病跑
}
mux := buildRouter(st)

srv := &http.Server{Addr: cfg.Addr, Handler: middleware.WithCORS(mux)}
go srv.ListenAndServe()

quit := make(chan os.Signal, 1)
signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
<-quit
ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
srv.Shutdown(ctx)
```

### 6. 写 Dockerfile

```dockerfile
FROM golang:1.26-alpine AS build
RUN apk add --no-cache git
WORKDIR /src
ARG GOPROXY=https://goproxy.cn,direct
ENV GOPROXY=${GOPROXY}
ENV GOPRIVATE=github.com/quanttide/*
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/<app>-server ./cmd/server

FROM alpine:3.20
RUN addgroup -S app && adduser -S -G app app
COPY --from=build /out/<app>-server /usr/local/bin/<app>-server
USER app
EXPOSE 8080
CMD ["/usr/local/bin/<app>-server"]
```

没有自有 module 依赖时可省 `apk add git` 与 `GOPRIVATE`，只留标准库时连 `go.sum` 都不需要。

### 7. 补 README、CHANGELOG、docs

README 四段起手：资源与路由表、目录结构、启动命令、验证命令。docs 三处：user-guide（怎么起、怎么配）、api-references（一资源一篇：路由、字段、状态码）、dev-guide（目录落位、加一个资源、服务边界）。

### 8. 验证

```bash
go build ./... && go vet ./... && go test ./...
```

### 9. 发布

打 `provider/v*` 标签触发流水线：质量门禁（`go vet` + `go test`）→ 构建推送镜像 → 应用级资源 `terraform apply`。镜像仓、FC 函数、状态桶这些前置资源先手工备齐，流水线只推不建。

## 现状不一致处

| 项 | 主流 | 例外 |
|----|------|------|
| module 名 | `github.com/quanttide/<应用>-provider`（20） | `<应用>/provider` 或 `<应用>/src/provider`（11）、裸 `<应用>`（2）、独立组织（qtfounder） |
| 目录布局 | 平铺 `internal/api`（7）或 `internal/handler`（11） | 业务域分片 `internal/<域>/`（6）、纯骨架只有 `cmd/server` + `config`（9） |
| 健康检查 | `GET /healthz`（13）或 `GET /health`（12） | 8 个两者都没有 |
| 处理函数包名 | `internal/api` / `internal/handler`（合计 18） | 域分片与骨架仓没有这一层（15） |
| 内容源 | 多数仓没有（28/33 无 `/content` 路由） | 有的仓：`go:embed` 进二进制（4，改内容 = 发版）、运行时读对象存储；存储用 OSS SDK 的是 14 个 |
| 配置装配 | 只有环境变量（30） | `CONFIG_PATH` 三段式（3） |
| 优雅关闭 / slog | 有（各 8） | 直接 `ListenAndServe`、`log` 打日志（24） |
| `internal/version` | 有（5） | 版本只活在 CHANGELOG 与标签里 |
| 纯标准库 | 13/33 无 `require` | 20/33 引第三方（OSS SDK、gorm、自有 toolkit） |
| 二进制名 | 无主流：`<应用>-server`（8）、`provider-server`（6）、领域短名 `course-server` 等（5）、`server`（2） | 新仓按 `<应用>-server`，与 module、镜像、环境变量前缀同用一个短名 |
| 构建基础镜像 | `golang:1.26-alpine` + `alpine:3.20`（19/21） | `golang:1.22-alpine` + `alpine:3.19`；Rust+Go 混合（qtrecurit）；Python（uv） |
| 监听端口 | 8080（19/21） | 9000（1）、其余仓没写 EXPOSE |

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| 容器启动即退出，日志报存储初始化失败 | FC 容器只有 `/tmp` 可写，store 路径指到了只读目录 | 落 `/tmp` 下，并当成临时盘（重启即失） |
| 内容读不到，前端白屏 | 内容源没配却给了空默认 | 内容源缺配置直接启动失败，不给空默认 |
| `go build` 卡在下载自有 module | 新版本 tag 未被代理与校验库收录，代理不会回退 `direct` | `GOPRIVATE=github.com/quanttide/*`，构建镜像装 `git` |
| 镜像能跑但 FC 访问不通 | `EXPOSE`、默认 `addr`、FC 容器端口三处不一致 | 三处对齐同一端口 |
| 改了内容没生效 | 内容经 `go:embed` 编进二进制 | 重新构建发版；要热更改走对象存储源 |
| 换驱动后读写路径不对 | `Config.Path` 语义随驱动变 | `file` 传路径，对象存储传桶名 |
| 换个 provider 分不清该读哪组变量 | module 名、镜像名、环境变量前缀各写一套 | 三者统一用 `<应用>` 这个短名 |
