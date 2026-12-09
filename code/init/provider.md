# Provider 初始化

provider 是应用侧的数据面服务：Go 单个二进制，容器部署到阿里云 FC，只做资源存取与内容下发。qtdata 与 qtclass 两个 provider 已跑通同一套骨架，新建一个照此落位，不要重新发明装配顺序。

## 规则

- 落位固定 `src/provider/`，与 `src/studio` 等并列；module 名 `github.com/quanttide/<app>-provider`
- 配置只走 `internal/config`：默认值写在 `Load` 里 → 可选 JSON 文件（`CONFIG_PATH`）→ 环境变量逐项覆盖；环境变量前缀 `<APP>_`
- 每项配置给默认值，只有「不给就起不来」的必需项例外（内容源、镜像地址），缺了让进程启动失败，不给空默认
- 持久化只经 `internal/store`：`Store` 接口 + `Config{Driver, Path}` + `New` 按驱动分发；`file` 为默认驱动，生产换对象存储
- `Config.Path` 的语义随驱动变：`file` 是本地路径，对象存储是桶名
- 读接口一律返回 `error`：对象存储会失联，「读不到」不能伪装成「0 条」
- 路由用 `net/http` ServeMux 的「方法 + 路径」模式（Go 1.22+）；领域资源 CRUD 路径 `/api/v1/<app>/<collection>`，五个动作共用一套泛型处理函数
- 健康检查端点必须留，内容按需挂只读端点
- 日志用 `slog`，格式可选 text / json，容器里用 json
- `main` 的装配顺序固定：`config.Load` → 日志 → `store.New` → `buildRouter` → `http.Server` → 信号监听优雅关闭
- `Dockerfile` 多阶段：`golang:1.26-alpine` 构建（`GOPROXY=https://goproxy.cn,direct`、`CGO_ENABLED=0`、`-trimpath -ldflags="-s -w"`），`alpine:3.20` 运行，非 root 用户，`EXPOSE` 与默认监听端口一致
- 依赖自有 toolkit 时，构建阶段必须 `GOPRIVATE=github.com/quanttide/*` 并在构建镜像里装 `git`
- 版本号放 `internal/version/version.go` 的 `var Version`，发版时改；CHANGELOG 一节对一个 `provider/v*` 标签
- 内容两条路选一条：`go:embed` 进二进制（改内容 = 发一版），或运行时读对象存储（改内容 = 传对象，一分钟内生效）；载荷带 `version` 字段让客户端判断能否渲染

## 目录落位

```text
src/provider/
├── cmd/server/main.go          装配与优雅关闭
├── internal/
│   ├── config/config.go        默认值 + 可选 JSON + 环境变量覆盖
│   ├── store/                  Store 接口、Config{Driver,Path}、New 分发、file / oss 驱动
│   ├── api/ 或 handler/        路由注册与处理函数
│   ├── content/                内容数据与读取面（可选）
│   ├── middleware/             CORS
│   └── version/version.go      var Version
├── Dockerfile
├── go.mod
├── README.md                   资源与路由表 + 结构 + 启动 + 验证
├── CHANGELOG.md
└── docs/                       user-guide / api-references / dev-guide
```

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
		Addr:          getEnv("LISTEN_ADDR", ":8080"),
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

## 两个 provider 现状不一致处

同一套骨架在两仓的落地并不完全一致，新仓按左列取齐：

| 项 | qtdata | qtclass |
|----|--------|---------|
| 处理函数包名 | `internal/api` | `internal/handler` |
| 健康检查 | `GET /health` | `GET /healthz` |
| 领域路由 | `/api/v1/<app>/<collection>` | 平铺 `/courses`、`/cohorts`、`/content` |
| 内容源 | `go:embed` 进二进制 | 运行时读对象存储，本地切目录 |
| 配置装配 | `Load(path)`：JSON + 环境变量 | `Load()`：只有环境变量 |
| 优雅关闭 | 有，10 秒超时 | 无，直接 `ListenAndServe` |
| 外部依赖 | 纯标准库 | 自有 toolkit（身份） |
| `internal/version` | 有 | 无 |

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| 容器启动即退出，日志报存储初始化失败 | FC 容器只有 `/tmp` 可写，store 路径指到了只读目录 | 落 `/tmp` 下，并当成临时盘（重启即失） |
| 内容读不到，前端白屏 | 内容源没配却给了空默认 | 内容源缺配置直接启动失败，不给空默认 |
| `go build` 卡在下载自有 module | 新版本 tag 未被代理与校验库收录，代理不会回退 `direct` | `GOPRIVATE=github.com/quanttide/*`，构建镜像装 `git` |
| 镜像能跑但 FC 访问不通 | `EXPOSE`、默认 `addr`、FC 容器端口三处不一致 | 三处对齐同一端口 |
| 改了内容没生效 | 内容经 `go:embed` 编进二进制 | 重新构建发版；要热更改走对象存储源 |
| 换驱动后读写路径不对 | `Config.Path` 语义随驱动变 | `file` 传路径，对象存储传桶名 |
