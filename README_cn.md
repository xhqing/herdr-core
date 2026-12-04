# herdr-core (`hc`)

[English](README.md)

![License-Apache_2.0-blue](https://img.shields.io/badge/License-Apache_2.0-blue)
![Version-0.1.23-blue](https://img.shields.io/badge/Version-0.1.23-blue)
![Type-Library-9CF](https://img.shields.io/badge/Type-Library-9CF)

`hc` 运行程序与编码 agent 的终端，你离开后终端依然存活。agent 可以启动其它 agent、派活、收回结果；你可以接入任意终端接管。

core 本身不画界面。你可以从 shell、agent 或自己的 App 使用它。

## 安装

Linux 与 macOS：

```sh
curl -fsSL https://releases.herdr.dev/core/install.sh | sh
```

Windows（PowerShell）：

```powershell
powershell -c "irm https://releases.herdr.dev/core/install.ps1 | iex"
```

Linux 与 macOS 提供 x86_64 与 aarch64 构建，Windows 提供 x86_64 构建。Linux 构建为静态链接。在 Windows 上，模板与带引号的 shell 命令需要 PATH 里有 `sh`（Git for Windows 自带）。

运行 `hc update` 更新，运行中的终端不受影响。当某个命令或 App 启动一个已停止的 core 时，Linux 与 macOS 会从非交互式登录 shell 加载导出变量（包括 macOS 的 `.zprofile` 设置），登录 PATH 优先，调用方 shell 独有的目录追加在后。通过 systemd 或 launchd 启动时同样保留用户服务管理器的设置，登录导出优先。Windows 上程序使用用户与系统环境，包括 PATH。

更新与 `hc server restart` 会保留运行中 core 的环境。对已停止的 core 用 `hc server start`，或用 `hc server restart --fresh` 采用 Herdr 之外某个 shell 的环境。若更新在无保存环境时隐式启动替代进程，则使用平台默认值。

保存失败时重启仍按上述规则进行。Linux 与 macOS 上保存的设置三分钟后过期、不能跨启动沿用；Windows 上被快速重启截断的重启可再用一次。普通的 SIGTERM 会保留终端与屏幕，但不保存设置。新的启动器仍会选择会话位置，在 macOS 上还决定从 SSH 还是 launchd 启动。

信任与签名细节见 [security](docs/security.md)。

## 运行后离开再回来

```sh
hc run cargo test                  # 流式输出并等待结束
hc run --bg --name web bun dev     # 启动后返回
hc ls                             # 查看存活终端
hc attach web                     # 接管；Ctrl+\ 脱离
hc read web --lines 100            # 不接入地读取
```

关闭查看器不会结束程序。等待中的运行默认 180 秒后签退，程序继续运行。它会打印终端地址，方便你再次读取或等待。

对即使程序丢失也想保留的终端，用 `hc run --keep`。恢复时启动一个全新 shell，绝不重跑任务。正常退出或显式结束仍会终止它。

要在新 shell 上方显示丢失的 keep 程序最后一次保存的屏幕，在下面所述的同一个 config.toml 里设置 `restore_screen = true`，默认关闭，改动在下次恢复时生效。分隔线标出旧程序结束的位置；Windows 上其屏幕在历史记录里。`hc read` 会包含这段旧输出，因此读取它的脚本可以匹配丢失程序的文本。每份保存的屏幕只消费或丢弃一次，即使该设置关闭。没有任何东西可保存的断电会从空白开始。

## 默认 shell

不带程序时，`hc run --bg` 启动本机 shell：Unix 上是 `$SHELL`（或 `/bin/sh`），Windows 上优先 PowerShell 7，否则 Windows PowerShell。在 `~/.config/herdr-core/config.toml`（Windows 上是 `%APPDATA%\herdr-core\config.toml`，设置了 `$XDG_CONFIG_HOME` 时是其下的 `herdr-core/config.toml`）中覆盖：

```toml
shell = ["nu"]
# Windows Git Bash（字面字符串保留反斜杠）：
# shell = ['C:\Program Files\Git\bin\bash.exe', '--login', '-i']
```

该列表是可执行文件后跟独立参数，不要额外给路径加引号，且必须含非空可执行文件。改动在下次新建 shell 或 keep 恢复（包括重启后的恢复）时生效，无需重启 core。运行中的终端、显式程序与带引号的命令行保持原行为。配置错误会报 config 错误；无法启动的 shell 报 `spawn_failed`。恢复保持待定并重试，错误记在 `core.log`（配置）或 `holder.log`（启动）里，绝不静默回退到其它 shell。

## 草稿等待

发送与父级备注会等你发送或清空未完成的草稿，最久到你最后一次按键后 60 秒。在同一个 config.toml 中：

```toml
notes_quiet = 3 # 父级备注前的静默秒数
draft_wait = 60 # 草稿阻塞发送与备注的秒数；0 表示只保留静默停顿
```

两项设置对下次投递生效，无需重启 core。值必须是能装进 duration 的有限秒数（负数按 0 处理）。配置无效时投递使用默认值，并在 `core.log` 里记录一次配置错误。反向发送至少允许默认的 60 秒草稿保持。父级配置超过 60 秒时，仍可能比子级在其反向发送上限之下的配置等得更久，导致子级反向发送超时。

## agent 运行 agent

给 agent `hc --skill`，它会一次性打印 agent 文档，包括如何委派、等待、回报与清理。

[模板](docs/templates.md)给 agent 一个命令与角色。保存该页的 reviewer 示例后：

```sh
hc templates
hc run --bg --name review reviewer "Review src/x.rs. Read-only."
hc send review "Focus on the error path."
hc read review --lines 100
```

在 hc 终端里启动的 agent 会成为它的子级。它们可以用 `hc send` 回报，用 `hc wait --children all` 等待自己的子级。子级需要注意或结束时，父级会收到备注。除非用 `--outlive-parent` 启动，子级随父级结束。Unix 上结束终端会挂断其程序与前台作业，而不是追杀已脱离的进程。用 `nohup` 或 `setsid` 刻意脱离的程序可以继续运行，包括后台服务（其端口仍被占用）。意外的 holder 丢失仍会用继承的清理令牌结束被遗弃的程序（包括脱离的程序）。Windows 保留其 job object 清理机制。更新中保持存活的终端在重建前沿用旧 holder 的行为。

## 每台机器

```sh
hc machine add my-ssh-host --name box
hc run --on box --cwd /srv/app cargo test
hc attach box/t3
```

用你的 run 返回的地址，而不是示例里的 `box/t3`。程序与文件留在那台机器上；本地 core 把它的终端纳入同一列表。[Machines](docs/machines.md)涵盖 SSH、自定义连接、远程文件与重连。

## 状态来自程序本身

agent 可以通过 OSC 7501（程序状态协议）声明自己在工作、完成、阻塞或出错。core 只存储它报告的内容，不从屏幕文字猜测，也不识别 agent 品牌。不报告状态的程序就没有状态。

用 `hc get review` 看快照，或用 `hc events` 跟踪变化。

## 编写自己的客户端

`hc schema` 以 OpenRPC + JSON Schema 打印请求/响应 API。[API 文档](schema/README.md)涵盖连接、终端流、事件与状态。用 `hc connect` 通过 stdin/stdout 承载协议（包括经 SSH）。

## 文档

- [命令](docs/commands.md)：由二进制的帮助生成。
- [机器](docs/machines.md)：跨机器使用。
- [模板](docs/templates.md)：可复用的 agent 角色。
- [安全](docs/security.md)：访问、状态与更新。
- [API](schema/README.md)：编写客户端。

快速查询可运行 `hc --help` 或某个命令的帮助，如 `hc run --help`。agent 用 `hc --skill`。

## 从源码构建

需要 Rust、Zig 0.16 与 just。CI 在 [.github/workflows/ci.yml](.github/workflows/ci.yml) 里固定 Rust 版本。

```sh
git submodule update --init --depth 1
cargo build --locked -p herdr-core
just check
```

`just install` 安装当前检出并重启 core，运行中的终端不受影响。运行中的 core 保留其环境；若没有运行中的 core，新启动的只取登录自身的变量（PATH、HOME、USER、SHELL、locale、SSH agent 与标记、display、会话路径；见 `scripts/restart-core.sh`），绝不取构建 shell 的其它变量。

`just docs` 刷新命令参考，`just docs-check` 检查它与示例，CI 跑同样的测试。

贡献者设置与检查见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 版权与署名

Copyright (c) 2026 xhqing and contributors.

本项目按 [Apache-2.0](LICENSE) 授权（上游许可证，在本 fork 中保留）。`hc --licenses` 打印包含的第三方许可证；依赖变更后用 `just notices` 重新生成。

复用本作品时请保留上游版权声明与本署名，并注明来源：[xhqing/herdr-core](https://github.com/xhqing/herdr-core)。本仓库 fork 自 [herdrdev/herdr-core](https://github.com/herdrdev/herdr-core)；上游代码保留其原许可证与署名。
