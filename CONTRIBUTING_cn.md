# 贡献指南

在 [issues](https://github.com/herdrdev/herdr-core/issues) 里报告问题与请求功能。写 PR 前先在 issue 里讨论较大的改动。保持 PR 小而聚焦，行为变更要加测试。

core 是 agent 中立的终端运行时，不是多路复用器。我们不加入针对具体 agent 的集成或钩子。agent 状态只来自 OSC 7501，见 [core 的状态文档](schema/README.md#status)。针对具体 agent 的状态支持属于程序或其集成，不属于 core。

## 环境准备

安装 Rust（CI 固定 1.95.0）、Zig 0.16.0、[just](https://just.systems/) 以及对应系统的 C 链接器/工具链。Windows 上用 MSVC 工具链与 Git for Windows 的 `sh`。

```sh
rustup component add rustfmt clippy
cargo install cargo-deny --locked
git submodule update --init --depth 1
```

Linux 与 macOS 上还要安装用于类型检查 Windows 代码的目标：

```sh
rustup target add x86_64-pc-windows-msvc
```

## 检查

```sh
cargo build --locked -p herdr-core
just check
just docs-check
```

`just check` 运行格式、cargo-deny、clippy 与全量测试。`cargo test --locked` 只跑测试。Windows 上用 `just test` 先获取固定版本的 ConPTY 再测试。测试使用隔离会话，不要指向运行中的 core。

把操作系统相关代码放在 `platform/` 及其共享接口后面，共享代码里不要出现 `cfg` 分支。项目规则见 [AGENTS.md](AGENTS.md)。

改动依赖后运行 `just notices`（Unix，需要 `jq`）并检查生成的许可证，同时保持[非 Cargo 声明](distribution/notices/README.md)为最新。`hc --licenses` 与每个发布归档都带这些文本。

PR 目标分支是 `master`，只有维护者发布版本。发布时在 CHANGELOG.md 对应版本下写出用户能感知的变化。

## 向本 fork 贡献（xhqing/herdr-core）

本仓库 fork 自 [herdrdev/herdr-core](https://github.com/herdrdev/herdr-core)，上述上游规则继续适用于运行时与发布。

你的贡献归你本人：提交 PR 不会把著作权转让给本项目或其维护者。通过贡献，你同意你的贡献按本项目许可证（Apache-2.0，继承自上游）授权，使项目可以使用、修改与再分发它。

团队流程：在分支（`feat/` / `fix/` / `chore/`）上工作，向 `master` 开 PR；CI（`ci-ok`）必须通过，分支保护要求分支为最新。不要直推 `master`。团队会话规则见 `.pi/APPEND_SYSTEM.md`。
