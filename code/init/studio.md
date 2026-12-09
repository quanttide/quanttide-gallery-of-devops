# Studio 初始化

studio 是内部工作台：顾问、运营在自己机器上干活的客户端，Flutter 一套代码出 Web 与桌面包。这一族仓里 studio 差两代——老仓是 `flutter create` 起手的平铺结构，新约定是把装配、路由、状态拆开。新建 studio 按新约定起，老仓只报不改。

## 命名

| 位置 | 命名 | 例子 |
|------|------|------|
| 目录 | 固定 `src/studio` | `src/studio` |
| pubspec `name` | `<应用>_studio`，连字符改下划线 | `qtclass_studio`、`qtcloud_course_studio` |
| `description` | 中文一句话说这个台子干什么 | 「量潮课堂客户端」 |
| `applicationId` | `com.quanttide.<应用>_studio` | `com.quanttide.qtclass_studio` |
| 部署对象 | 桶 `<应用>-studio` | — |
| 发布标签 | `studio/*`（如 `studio/v0.2.2`） | — |

pubspec 名必须是合法 Dart 标识符，所以 `qtcloud-course` 的 studio 叫 `qtcloud_course_studio`，不能照抄仓名。`publish_to: 'none'` 全仓一致，不发布到 pub.dev。

## 规则

- `flutter create` 的默认名是 `studio`，建完第一件事改成 `<应用>_studio`，`description` 换成中文；`flutter create` 的默认英文 README 留着等于没写，README 必须写清这个台子服务谁、本地怎么起、怎么发一版
- 入口 `lib/main.dart` 只做入口（`main()` + `runApp`），根组件与依赖装配不回流 `main.dart`
- 新约定的分层（qtconsult 起，参考它的 `AGENTS.md`）：装配在 `app.dart`、路由集中在 `router.dart`、状态在 `states/`（`*_state.dart` / `*_cubit.dart`）、通用组件在 `views/`、数据服务在 `services/`、模型在 `models/`；老仓主流是 `main.dart` + `models/screens/services/widgets` 平铺，两者不要在同一仓混
- 路由用 go_router 时，URL 即状态：深链 `/:wid/:pid`，站内跳转一律 `context.go`，禁止 widget 内 `Navigator.push`；状态门用 `redirect` + `refreshListenable`，未知路径回首页
- 状态管理用 bloc 时：状态类 `*State`、逻辑类 `*Cubit`，cubit 文件不引 Flutter、公有方法返回 `void`/`Future<void>`；没上 bloc 的仓不强迁
- 业务域分片（qtdata 风格）：一个业务域一个目录，内含 `models/` `screens/` `views/`
- 通用模型优先取 pub.dev 上的 `quanttide_*` / `flutter_quanttide_*`；通用层挡路时允许自定义，不为迁就通用模型扭曲业务代码
- 环境配置走 `environment_config.yaml` → 生成 `lib/environment_config.dart`（仅 qtconsult 落地），不用 `--dart-define`
- 测试：`test/` 放模型、状态、路由与组件测试；`integration_test/` 是少数仓才有的端到端层
- 门禁三条，本地从严、与 CI 一致：`dart format --set-exit-if-changed --output=none .`、`flutter analyze`、`flutter test`
- 发布：只有推 `studio/*` 标签才部署——`flutter build web --release` → 上传桶 `<应用>-studio`（开静态网站托管）→ 刷新 CDN；分支推送与 PR 只跑到门禁为止（`if` 卡在 tag 上）

## 目录落位

老仓主流（约八成）：

```text
src/studio/
├── pubspec.yaml            name: <应用>_studio，publish_to: 'none'
├── analysis_options.yaml   flutter_lints
├── lib/
│   ├── main.dart           入口
│   ├── models/             领域模型
│   ├── screens/            页面
│   ├── services/           数据服务（provider 客户端、缓存）
│   └── widgets/            通用组件（部分仓叫 views/）
├── assets/                 样例数据、字体、图片
├── test/                   模型 / 屏幕 / 组件测试
├── web/ linux/ macos/ android/ ios/   平台壳
├── README.md
└── CHANGELOG.md
```

新约定（qtconsult / qtdata，按需增删）：

```text
lib/
├── main.dart               只做入口
├── app.dart                根装配（路由 / 环境配置 / 主题）
├── router.dart             路由表（go_router，URL 即状态）
├── states/                 *_state.dart / *_cubit.dart
├── services/               数据服务（provider 客户端、缓存）
├── screens/                页面
├── views/                  通用组件
├── models/                 领域模型
└── environments/           生成的 environment_config.dart
integration_test/           端到端（少数仓）
doc/ 或 docs/               设计说明（按需）
```

## 工作流

### 1. 建工程

```bash
mkdir -p src/studio && cd src/studio
flutter create . --project-name <应用>_studio --org com.quanttide
```

改名、换 description、换 README，三件事一次做完。

### 2. 装路由与状态（新约定才需要）

```yaml
dependencies:
  flutter: {sdk: flutter}
  go_router: ^18.0.1
  bloc: ^9.2.1
  flutter_bloc: ^9.1.1
  http: ^1.2.0
  quanttide_project: ^0.2.0      # 通用领域模型（有对应包时才加）
  flutter_quanttide_project: ^0.1.0
```

`main.dart` 只留入口；`app.dart` 装配路由与主题；`router.dart` 定路由表与状态门；页面不各自 `Navigator.push`。

### 3. 配门禁与部署

`.github/workflows/deploy-studio.yml` 一个文件管两件事：

```yaml
on:
  push:
    branches: ['**']
    tags: ['studio/*']
    paths: ['src/studio/**']
  pull_request:
    paths: ['src/studio/**']
```

门禁 job 跑三条；部署 job 加 `if: startsWith(github.ref, 'refs/tags/studio/')`，构建 Web 版并上传。约七成 studio 仓有这个 workflow，没有的先补再谈发布。

### 4. 写 README 与 CHANGELOG

README：这个台子服务谁、本地怎么起、怎么发一版；CHANGELOG 按 `studio/v*` 标签一节。

### 5. 验证

```bash
dart format --set-exit-if-changed --output=none . && flutter analyze && flutter test
flutter build web --release
```

## 现状不一致处

| 项 | 主流 | 例外 / 新约定 |
|----|------|------|
| pubspec 名 | `<应用>_studio` | `studio`（脚手架默认，分不清是哪个应用）、`studio_lab`（实验室工程） |
| `description` | 中文 | 约三成还是 `flutter create` 默认英文 |
| `lib` 分层 | `main.dart` + `models/screens/services/widgets` 平铺 | 新约定 `app.dart` / `router.dart` / `states/` / `views/`（86 个仓里分别 5、13、3、4 个） |
| 路由 | `Navigator` / 自建 | go_router（15/86） |
| 状态 | 各家自管 | bloc（11/86）、provider（8/86） |
| 环境配置 | 写死或 `--dart-define` | `environment_config.yaml`（仅 qtconsult） |
| 端到端 | 只有 `test/` | `integration_test/`（4/86） |
| 部署 | 有 `deploy-studio.yml`（约七成） | 手工发 |
| README | 写清定位与命令 | 直接留 `flutter create` 默认英文文本 |

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| `flutter analyze` 与本地不一致 | 本地没跑 format，CI 用 `--set-exit-if-changed --output=none`（只查不改，diff 照样红） | 提交前跑门禁三条，与 CI 同命令 |
| 分支推送就触发部署 | 部署 job 没用 `if` 卡标签 | 部署限定 `refs/tags/studio/*` |
| 多仓 studio 同时构建时混淆 | pubspec 名都是 `studio` | 名改成 `<应用>_studio` |
| 页面里 `Navigator.push` 后深链失效 | 路由没走 `router.dart` | 走 go_router 的仓统一 `context.go` |
| 改接口地址要改代码 | 用了 `--dart-define` 或写在常量里 | 走 `environment_config.yaml` 生成 |
| Web 首页 403 | 桶没开静态网站托管，缺默认页 | 桶配 `index.html` 默认页再刷 CDN |
