# OSS + CDN

静态站点经 OSS 桶 + 阿里云 CDN 发布后白屏，多为入口文件的缓存窗口；上传顺序决定成败。

## 规则

- 入口文件（`index.html`，及 Flutter Web 的 `manifest.json`、`flutter_bootstrap.js`）必须先传、带 `Cache-Control: no-cache`；其余资源才可整包长缓存上传
- 整包上传用 `--exclude` 排除入口文件，避免长缓存覆盖入口的 no-cache 元信息
- 用户端白屏但本机请求全 200 时，先刷 CDN 边缘缓存，再核对资源可达性（`main.dart.js`、`assets/FontManifest.json`、`canvaskit.wasm` 应全 200）

## 工作流

### 1. 入口文件先传 no-cache

```bash
for f in index.html manifest.json flutter_bootstrap.js; do
  ossutil cp build/web/$f oss://<BUCKET>/$f -f --meta=Cache-Control:no-cache
done
```

### 2. 整包长缓存上传（排除入口文件）

```bash
ossutil cp build/web/ oss://<BUCKET>/ -r -f \
  --exclude "index.html" --exclude "manifest.json" --exclude "flutter_bootstrap.js" \
  --meta=Cache-Control:public,max-age=31536000
```

### 3. 上传后刷新 CDN

```bash
ossutil 提交后刷新目录，让边缘节点回源拿新版：
aliyun cdn RefreshObjectCaches --ObjectPath https://<DOMAIN>/ --ObjectType Directory
```

### 4. 白屏排查顺序

1. 刷 CDN（`RefreshObjectCaches`，Directory 刷 `/`）——边缘缓存了脏入口页时一刷就好
2. 仍白屏：浏览器控制台看第一条报错，逐个核对资源可达性
3. 排除资源问题后，再看渲染器首包（CanvasKit wasm 数 MB，弱网下白屏数秒属加载慢，不是故障）

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| 部署后用户端白屏，本机 curl 全 200 | 整包先传、入口页带长缓存落地，窗口期内被 CDN 边缘节点缓存 | 按本文件顺序重排上传；已污染节点刷 CDN |
| 长缓存后改版不生效 | `main.dart.js` 等长缓存资源名不带 hash | 每次发版后刷新 CDN 目录（工作流第 3 步） |
| CDN 刷了还白 | 浏览器本地缓存 | 强刷（Ctrl+F5）确认，再查控制台 |
