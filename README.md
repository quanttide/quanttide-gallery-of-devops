# 量潮DevOps工程案例

## 定位

研发流程的自动化与形式化：让规划、编码、构建、测试、发布、部署、运维、监控八阶段里的每一步都能被工具自动、可重复、可审计地完成。目录按阶段划分，另设平台一层收 DevOps 依赖的环境与服务；阶段之内一个主题一个文件。

## 分类标准

先归阶段，再看主题。阶段回答「这条经验挡住的是哪一步」，主题回答「它讲的是哪一个对象」，文件名只写对象，不重复动作。所有条目都写成完整文章：流程性内容写成工作流，单点经验展开为「现象 → 原因 → 处理」。

同一做法在多个阶段都成立、且属于流程所依赖的平台（shell、GitHub、飞书等），归平台。

## 目录

### 编码

- [push.md](code/push.md)：推送与克隆——TLS 握手失败、分离头指针推空、远端领先被拒。
- [submodule.md](code/submodule.md)：子模块——三处名字不一致、指针回退丢提交、空仓挂载不上。
- [move.md](code/move.md)：文件移动与改名——`git mv` 适用范围、改名漏暂存、空目录不被追踪。
- [commit.md](code/commit.md)：提交与锁——查全量暂存、`index.lock` 残留、并行会话同树提交。
- [init/provider.md](code/init/provider.md)：provider 服务初始化——命名（module、二进制、镜像统一 `<应用>-provider`，另含 env 前缀 / 状态键 / FC 函数名）、三种目录落位、配置三段式、store 抽象（`file` + 对象存储两个驱动初始化即写完，OSS 是必做项）、三个特殊文件（CONTRIBUTING 必写 OSS 必用、禁 `tmp/`、禁 profile 事实源三条）、Dockerfile 与 33 仓现状对照。
- [init/site.md](code/init/site.md)：site 门面站初始化——`<应用>-site` 包名、Vite 五脚本、内容进 `data/`、`site/*` 发布。
- [init/lite.md](code/init/lite.md)：lite 轻端初始化——`<应用>-lite` 包名、SPA 与 Taro 两形态、页签外壳、`lite/*` 发布。
- [init/studio.md](code/init/studio.md)：studio 工作台初始化——`<应用>_studio` 包名、lib 分层、门禁三条、`studio/*` 才部署。
- [init/cli.md](code/init/cli.md)：cli 命令行初始化——crate 带 `-cli` 二进制不带、两级子命令、退出码四码、`cli/*` 发布。

### 构建

- [cargo.md](build/cargo.md)：cargo 与制品——锁文件、工作目录、增量编译、clippy、打包数据等 7 个坑。
- [flutter.md](build/flutter.md)：Flutter 构建产物——Linux bundle 的产物路径与定位流程。
- [python.md](build/python.md)：Python 包管理——PEP 668 拦截、镜像源实测、长时间无输出。
- [dependencies.md](build/dependencies.md)：依赖源——crates.io 与 pub.dev 的 API 差异。
- [myst.md](build/myst.md)：MyST 写入——tab 围栏成对与写后检查。

### 测试

- [screenshot.md](test/screenshot.md)：截图与窗口注入——Wayland 下失效的工具链与可用路径。

### 发布

- [contract.md](release/contract.md)：发布契约——版本号格式与归一化、三份事实源一致、三阶段发布顺序、失败回滚与预检七项。

### 部署

- [myst.md](deploy/myst.md)：MyST 文档站点发布到 GitHub Pages 的标准流程。
- [aliyun.md](deploy/aliyun.md)：aliyun CLI——按需安装产品命令集、询价走 BSS OpenAPI。
- [snap.md](deploy/snap.md)：snap——`snap saved` 列出快照的正确用法。
- [docker.md](deploy/docker.md)：docker——拉取进度数据的位置、受限镜像。
- [terraform.md](deploy/terraform.md)：Terraform——alicloud provider 走本地镜像绕开在线下载。
- [oss-cdn.md](deploy/oss-cdn.md)：OSS + CDN 静态站点发布——入口文件上传顺序与白屏排查。
- [flutter.md](deploy/flutter.md)：Flutter Web——CDN 托管下 Service Worker 缓存种子数据，种子更新而缓存不失效。
- [provider.md](deploy/provider.md)：provider 部署的自动化一侧——镜像 attestation、tag 不可变、没有流水线时 tag 不触发、手工发版漏改版本号；函数形态与网关路由指向基础设施案例集。

### 运维

- [process.md](operate/process.md)：进程——`pkill -f` 会连当前 shell 一起杀。
- [service.md](operate/service.md)：服务挂起——事件循环被首个失败请求阻塞。
- [profiling.md](operate/profiling.md)：Python 进程诊断——py-spy 要装在目标进程所在容器。

### 平台

DevOps 依赖的平台，不对应单一阶段。

- [shell.md](platform/shell.md)：shell——agent / CI 场景下驱动 shell 的四个坑。
- [github-cli.md](platform/github-cli.md)：GitHub CLI——组织创建、搜索字段、contents 接口报错链。
- [lark-cli.md](platform/lark-cli.md)：lark-cli——身份参数互斥、schema 选项、分页污染 stdout 等五条。

## 关于空阶段

规划、监控两站暂无条目。语料来自失败记录，失败集中在版本控制、构建与外部工具链；规划阶段的问题多是判断，监控阶段的问题多以指标形式存在，两者都没有沉淀成「现象 → 做法」。这里留空，不硬凑。

## 来源

条目自 `quanttide-founder` 案例集迁入（2026-10-21，编码 15、构建 14、测试 3、部署 4、运维 3、跨阶段 7，共 46 条），随后按主题拆成单文件、全部改写为完整文章。迁入时的条目数与现在不可直接对照，以目录里实际文件为准。
