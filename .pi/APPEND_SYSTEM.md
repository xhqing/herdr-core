# herdr-core 团队会话硬约束

本项目是 xhqing 团队 dev-agent（Atlas）名下子项目。本文件只放团队会话必须遵守的硬约束，上游 `AGENTS.md` 的维护规则继续有效，两份文件都不复制对方内容。

## 会话角色

- 主工作区的 main 分支（本仓默认分支是 `master`）= **subLeader**：只管本仓库——local `master` 只做快进同步；从自身 main 建 / 删任务 worktree；派 Worker；按本仓流程合并 PR、发本仓版本、回收 Worker；对上级 Agent 项目与兄弟子项目只读。
- 其它分支 worktree = **Worker**：只干当前 worktree 里的活；干完向派单 Leader 汇报；不碰 local `master`、不建删 worktree、不合并 PR、不发版、不写当前 worktree 以外的项目。

## 开发与提交纪律

- 任何改动先建 worktree（目录名 `herdr-core-<事项>`，分支 `feat/` / `fix/` / `chore/`），local `master` 不承载写操作、不直推远端 master；改动走 `/add` → `/commit` → push 分支 → PR + CI。
- 团队通用规则由全局配置在任何工作目录自动加载，本文件不重述、不写跨仓库路径到 `settings.json`，项目级资源只放本仓库自己的 `.pi/`。
- 上游维护规则原样保留：许可证仍是 Apache-2.0，不改上游 `AGENTS.md` 正文；发布只由 Can 打 `v*` tag，团队会话不擅自发版。
- commit message 沿用上游约定：小写 conventional commits、单行、不加 AI co-author 行；PR 合入 master 须 CI 通过且 Can 批准，squash 合并。
- 测试与检查按上游 `AGENTS.md` 执行：`just check`（格式、clippy、全量测试）在提 PR 前跑；TDD，一个行为一个测试；改 agent-facing 行为时同步 `crates/herdr-core/src/SKILL.md`。
- 测试与冒烟必须用隔离的 `HC_SESSION` 与 `/var/tmp` 下临时 XDG 目录，不碰本机真实 core、Herdr 与运行中的 agent；真实 agent 冒烟会花钱，跑前先问。
