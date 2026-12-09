# agent-profile — 个人工程画像

跨项目、跨机器持久的个人协作画像：思维方法、设计原则、沟通风格、讲解口径。
由 AI（ZCode 等）在日常任务中自动沉淀维护，本人可随时直接手改，AI 以文件当前内容为准。

## 仓库结构

- `PROFILE.md` — 画像正文（四层：思维方法 / 设计原则 / 沟通风格 / 讲解口径）
- `DISTILL.md` — 沉淀规则（AI 何时写、写什么、怎么提交）
- `commands/distill.md` — `/distill` 自定义命令（复制到 `~/.zcode/commands/` 使用）

## 新机器恢复（三步）

1. 克隆本仓库：

   ```
   git clone https://github.com/duanhf2012/agent-profile ~/.zcode/profile
   ```

2. 创建用户级全局指令 `~/.zcode/AGENTS.md`（本机所有项目自动加载），内容：

   ```markdown
   # 全局个人协作约定（所有项目生效）

   ## 个人工程画像
   - 画像仓库位于 `~/.zcode/profile/`（Git 仓库，远端 GitHub agent-profile）。
   - 每次会话开始处理任务前，读取一次 `~/.zcode/profile/PROFILE.md`，按其中的原则与风格协作。
   - 画像只放跨项目持久的个人偏好/原则/风格；项目专属事实写入各项目自己的记忆库，不进画像仓库。

   ## 沉淀约定
   - 任务收尾时按 `~/.zcode/profile/DISTILL.md` 自查并沉淀；用户说"沉淀"或 /distill 时立即提炼。
   - 沉淀提交信息：`沉淀: <主题>`；push 前必须先询问用户。

   ## 沟通默认
   - 回复默认简体中文；代码标识符、协议名、命令保留英文。
   ```

3. （可选）启用 `/distill` 命令：把 `commands/distill.md` 复制到 `~/.zcode/commands/distill.md`。

## 接入其它 AI 工具（Codex / Claude Code）

画像仓库只有一份，任何支持"用户级全局指令文件"的工具都能接，不用复制仓库：

| 工具 | 全局指令文件位置 | 接法 |
|---|---|---|
| ZCode | `~/.zcode/AGENTS.md` | 已接好 |
| Codex CLI | `~/.codex/AGENTS.md`（老版本为 `~/.codex/instructions.md`） | 写入"新机器恢复"第 2 步的同一份模板 |
| Claude Code | `~/.claude/CLAUDE.md` | 同上 |

目录名 `~/.zcode/profile` 只是位置习惯，其它工具的指针照写这个路径即可。多工具指向同一份画像：谁沉淀都写进同一处，"push 前经本人确认"的闸对所有工具生效。

## 维护

- AI 在任务收尾按 DISTILL.md 自动更新并本地提交；**push 前必须经本人确认**。
- 多台机器使用时：开工前 `git pull`，AI 沉淀后按确认结果 `git push`。
