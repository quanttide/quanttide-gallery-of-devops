# CLI 初始化

cli 把仓里反复手动执行的步骤固化成命令，并把配套的 agent skill 编译进同一个二进制。各应用的 cli 是一套 Rust clap 骨架，命名与退出码都有定式，别自己另起。

## 命名

| 位置 | 命名 | 例子 |
|------|------|------|
| 目录 | 固定 `src/cli` | `src/cli` |
| crate 名 | `<应用>-cli` | `qtcloud-devops-cli` |
| 二进制名 | `<应用>`，不带 `-cli` | `qtcloud-devops` |
| 帮助行 `about` | 中文一句话 | 「量潮云命令行工具」 |
| skill 目录 | `<应用>-<动作>`，与 SKILL.md 的 `name` 一致 | `qtcloud-devops-release` |
| 发布标签 | `cli/*`（如 `cli/v0.1.0`） | — |

`cargo install <crate>` 之后敲的是 `qtcloud-devops`，不是 `qtcloud-devops-cli`：`[package] name` 带后缀、`[[bin]] name` 不带，两处分工固定。

## 规则

- `Cargo.toml` 元数据齐全：`authors = ["QuantTide <opensource@quanttide.com>"]`、`license = "Apache-2.0"`、`repository` 指向应用仓、`readme = "README.md"`、`keywords` 四件套（应用名 / quanttide / 领域词 / cli）、`categories = ["command-line-utilities"]`、中文 `description`
- 入口用 clap derive：`#[command(name = "<应用>", about = "<中文说明>", version)]`
- 一级子命令按**对象或阶段**命名，二级子命令用**动词**：一级 `code` / `build` / `test` / `plan` / `contract` / `release` / `deploy` / `status` / `audit` / `doctor` / `skills`，二级 `audit` / `publish` / `list` / `install`
- 参数长名写全拼，短名一个字母：`-v/--version`、`-y/--yes`、`-f/--force`、`-o/--output`、`--dry-run`、`--scope`
- 退出码四码，语义单点定义在 `src/core/exit.rs`：`0 OK` / `1 FINDINGS`（跑通有命中）/ `2 USAGE`（用法或环境错）/ `3 NOT_FOUND`（输入写法没错、对象不在）；命令只消费常量，不写字面量，并配一个「四码钉在 0..3」的冻结测试。新仓按此起——目前只有 qtcloud、qtclass、qtfounder 落了 `core/exit.rs`，老仓仍是各命令自定码值
- 内置 skill 放 `skills/<应用>-<动作>/SKILL.md`，编译期 `include_str!` 内嵌，运行时 `<应用> skills list|install --skill <名> --dir <目录>` 安装到目标仓 `.agents/skills/`；skill 目录名必须等于 frontmatter 的 `name`。带内嵌 skill 的是少数仓（qtcloud、qtclass 等），不是每个 CLI 都要装 skill
- 文档三件：README（命令示例 + 退出码表 + 开发三命令 `cargo build` / `cargo test` / `cargo clippy`）、CHANGELOG（一节一个 `cli/v*` 标签）、复杂 CLI 再加 `docs/dev-guide/`
- 发布流水线 `.github/workflows/release-cli.yml`：`cli/*` 标签触发，`scripts/validate-version.sh` 校验 tag 与 Cargo.toml 一致、`scripts/validate-changelog.sh` 校验 CHANGELOG 有该版本，然后 `cargo fmt --check` + `cargo test --locked` + `cargo clippy`，再按平台矩阵出二进制、上传 Release、发布 crate。约三分之一的 CLI 已接，新仓按此接

## 目录落位

```text
src/cli/
├── Cargo.toml            [package] name = "<应用>-cli"；[[bin]] name = "<应用>"
├── Cargo.lock            入库
├── scripts/
│   ├── validate-version.sh      tag 与 Cargo.toml 版本一致
│   └── validate-changelog.sh    CHANGELOG 有该版本一节
├── skills/<应用>-<动作>/SKILL.md  编译期内嵌的 agent skill
├── src/
│   ├── main.rs           clap 定义与命令分发
│   └── core/
│       └── exit.rs       退出码四码单点定义
├── README.md             命令示例 + 退出码表 + 开发命令
└── CHANGELOG.md
```

命令多了再分层：`src/core/` 放共用语义（退出码、契约读写），`src/commands/` 一命令一文件。

## 工作流

### 1. 建 crate

```bash
mkdir -p src/cli && cd src/cli
cargo init --name <应用>-cli
```

### 2. 定 Cargo.toml

```toml
[package]
name = "<应用>-cli"
version = "0.1.0-alpha.1"
edition = "2021"
description = "量潮<领域>命令行工具"
authors = ["QuantTide <opensource@quanttide.com>"]
license = "Apache-2.0"
repository = "https://github.com/quanttide/<应用>"
readme = "README.md"
keywords = ["<应用>", "quanttide", "<领域词>", "cli"]
categories = ["command-line-utilities"]

[[bin]]
name = "<应用>"
path = "src/main.rs"

[dependencies]
clap = { version = "4", features = ["derive"] }
```

### 3. 写命令面

```rust
#[derive(Parser)]
#[command(name = "<应用>", about = "量潮<领域>命令行工具", version)]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    /// 检查当前状态（无参数，直接跑）
    Status,
    /// 发布：预检 → 打标签 → 推送 → 建 Release
    Release {
        /// 版本号，格式 `vX.Y.Z` 或 `scope/vX.Y.Z`
        #[arg(short = 'v', long)]
        version: Option<String>,
        /// 跳过用户确认
        #[arg(long, short = 'y')]
        yes: bool,
    },
}
```

### 4. 定退出码

`src/core/exit.rs` 只定义四个常量，`main` 返回时按语义取；再加一条冻结测试防改值。

### 5. 内嵌 skill（需要时）

`skills/<应用>-<动作>/SKILL.md` 写好，`main.rs` 里用 `include_str!` 编进来，`skills install` 落盘到 `.agents/skills/`。目录名与 frontmatter `name` 不一致就报错退出。

### 6. 接发布流水线

`release-cli.yml`：tag `cli/*` → 校验版本与 CHANGELOG → fmt / test / clippy → 多平台构建 → 上传 Release 资产 → 发布 crate。

### 7. 验证

```bash
cargo fmt --check && cargo clippy && cargo test && cargo build --release
```

## 现状不一致处

| 项 | 主流 | 例外 |
|----|------|------|
| crate 名 | `<应用>-cli` | `qtcloud-asset`、`qtcloud-security`（不带 `-cli`）、`narrative-engineering` |
| 二进制名 | 与 crate 去后缀同名 | `qtcloud-think`、`qthealth`、`quanttide-meta-lab-cli` 未声明 `[[bin]]`；`narrative-engineering` 的 bin 叫 `material` |
| edition | 2021（老仓）/ 2024（新仓） | 两代并存，新仓按 2024 起 |
| 子命令面 | 阶段/对象两级 | 单层平铺（如 `blueprint` / `scope` / `quotation` / `delivery`） |
| 退出码 | 四码单点 `core/exit.rs`（qtcloud / qtclass / qtfounder） | 其余仓各命令自定码值 |
| 发布 | `release-cli.yml`（约三分之一） | 手工打 tag，无校验脚本 |
| 内嵌 skill | `skills/` + `include_str!`（qtcloud / qtclass 等少数） | 纯命令，不带 skill |
| 依赖 agent 层 | `agent-skills-rs`（只装 skill） | 还接 LLM（`quanttide-agent`），命令即一次 LLM 转换 |

crate 名缺 `-cli`、bin 名与 crate 名对不上，是这一族最常出现的名不副实，只能靠目录位置辨认归属。

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| 装完敲 `<应用>-cli` 说命令不存在 | `[[bin]] name` 忘了去后缀 | bin 名固定为 `<应用>` |
| 脚本按退出码判断失效 | 命令自己 return 了字面量码 | 只用 `core/exit.rs` 的常量 |
| 发布时版本对不上 | tag 与 Cargo.toml 各写一套 | `validate-version.sh` 在 CI 里拦 |
| `skills install` 装完名字不对 | skill 目录名与 frontmatter `name` 不一致 | 内嵌时比对，不一致直接失败 |
| 仓库里一堆 `cargo run` 脚本 | 操作没固化成子命令 | 一级按对象/阶段加子命令，别加自由长参数 |
