# 发布契约

发布由 `qtcloud-devops release` 一条命令闭环。规则不在文档里约定，而在实现里强制执行：版本号必须长什么样、发布前查哪七项、发布时按什么顺序写、失败退到哪一步。本文按实现逐条列明。

## 版本号

- 格式 `vX.Y.Z`；monorepo 加 scope 前缀，如 `cli/v0.8.3`；预发布带后缀，如 `cli/v0.8.3-rc.1`
- 必须 `v` 开头，否则拒绝；scope 只允许字母、数字、下划线、点、连字符
- 一切比对先归一化：去掉 scope 前缀和 `v`，`cli/v0.8.3` → `0.8.3`。CHANGELOG 条目、配置文件版本都按归一化后的号匹配
- 不带 `-v` 时自动检测版本号：取该 scope 最新 tag 与 tag 之后的提交，连同项目类型交给 LLM 决策增量，`--dry-run` 可先看建议

## 三个事实源必须指向同一版本

配置文件（`Cargo.toml` / `pyproject.toml`）、CHANGELOG 条目、git tag 是同一版本的三份记录，发布契约要求它们一致：

- Plan 阶段计算配置文件的版本更新，Execute 落盘
- 配置文件里有版本与目标不一致、又不在本次更新清单里的，计划直接拒绝
- CHANGELOG 必须存在且含目标版本条目；LLM 生成新条目失败不阻断，但已有条目缺失即中止
- tag 已存在时提示复用、不阻断；`--force` 才删除旧 tag 与旧 Release 后重建

## 发布顺序

三阶段，写操作全部集中在第三段：

1. **Plan（只读）**——算配置文件 diff、CHANGELOG 新条目、Cargo.lock 是否需同步，不写盘
2. **Confirm**——打印计划，`-y` 跳过确认
3. **Execute（只写）**——`--force` 先清理旧 Release 与远端/本地 tag → 写配置文件 → `cargo generate-lockfile` 同步 Cargo.lock（无变化则跳过）→ 写 CHANGELOG → git commit（只暂存 `Cargo.toml`、`pyproject.toml`、`Cargo.lock`、`CHANGELOG.md`）→ 建轻量 tag 打在 HEAD → 推 tag → 建 GitHub Release

顺序本身是契约：tag 打在提交之后，Release 正文取 CHANGELOG 该版本条目——scope 自己的 CHANGELOG 优先，没有才回退仓根。发布前后各打印一次 `release status`，让状态变化可见。

## 失败退到哪一步

- 推 tag 失败 → 删掉本地已建的 tag，再报错
- GitHub Release 创建失败 → 删掉已推的 tag
- Release 已存在按成功处理，`gh` 未安装则按失败回滚
- 每一步幂等：tag 已存在就跳过创建。失败后直接重跑同一条命令，不会产生重复 tag 或 Release

registry 目标（PyPI / PubDev / Crates）本地不上传，只打印「由 CI 自动发布」——发布物归 CI，命令只负责版本与 Release。

## 预检七项

`release audit -v <version>` 全程不写盘，逐项给出通过与否：

| 项 | 检查内容 |
|------|----------|
| 版本号格式 | 格式合法；省略 `-v` 时改走自动检测 |
| 配置文件一致性 | 各配置文件版本等于目标版本 |
| CHANGELOG | 文件存在且含目标版本条目 |
| 工作区状态 | 无未提交变更 |
| 标签冲突 | 目标 tag 未被占用 |
| 远程仓库 | origin 已配置且指向 GitHub |
| GitHub Release 同步 | 已发布 Release 的 body 与 CHANGELOG 条目逐字一致 |

## 发布状态

`release status` 按 scope 列出生命周期：`Unreleased`（无 tag）、`Pending`（tag 后还有未发布提交）、`Latest`（tag 后无提交且 CHANGELOG 对得上）、`Inconsistent`（CHANGELOG 缺该版本条目）、`Unknown`（数不出来）。

## 工作流

```bash
qtcloud-devops status                                # 前置：构建、测试、版本一致、工作区干净
qtcloud-devops release audit -v <version>            # 七项全过再发
qtcloud-devops release publish -v <version> --dry-run  # 预览计划
qtcloud-devops release publish -v <version> -y        # 发布
qtcloud-devops release status                         # 发布后确认
```

修复后重发同一版本，或 CI 未被触发时，用 `-f` 删旧重建以重新触发：

```bash
qtcloud-devops release publish -v <version> -y -f
```

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| CHANGELOG 未找到 x.y.z 版本记录 | 条目按去 scope、去 `v` 后的版本号匹配 | 补 `## [x.y.z]` 条目 |
| 存在版本号不一致的配置文件 | 盘上版本与目标不同且不在本次更新内 | 先同步配置文件版本再发布 |
| 标签已存在 | 同版本重跑 | 复用即可，要覆盖用 `-f` |
| 创建 GitHub Release 失败并回滚了 tag | `gh` 未安装或不可用 | 装好 `gh` 后重跑同一条命令 |
| CI 没被触发 | Release 事件没发出去 | `-y -f` 重新发布以触发 |
