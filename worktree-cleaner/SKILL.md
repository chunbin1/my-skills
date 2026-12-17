---
name: worktree-cleaner
description: 盘点当前仓库的 Git Worktree，结合证据（是否合入默认分支、PR 状态、未提交或未推送改动、锁定状态、失效条目、运行中会话占用）进行分类，并在每次操作前征得用户确认后逐个或分组安全移除并逐项校验。当 worktree 堆积（例如每个 Agent 任务或线程一个）、`git worktree list` 过长，或用户要求清理、修剪、整理 worktree 时使用。
license: MIT
metadata:
  author: claude-code-templates
  version: "1.0.0"
  tags: [git, worktree, cleanup, maintenance]
---

# Worktree 清理器（Worktree Cleaner）

Agent 和并行工作流经常会为每个任务创建一个 git worktree，但任务结束后往往没人清理。本 skill 用于找出所有 worktree，向用户展示每个 worktree 中的实际情况与证据，仅移除用户明确批准的项目，并在每一步操作后校验结果。

**由用户拍板。** 你负责收集证据、给出建议，并严格按批准的范围执行。在用户看到完整列表之前，绝不批量移除任何内容。

## 铁律（Hard Rules）

1. **所有破坏性命令前必须先询问。** `git worktree remove`、`git worktree prune`、`git worktree unlock` 以及 `git branch -d/-D` 都必须针对该 worktree 或指定分组获得用户批准。一个分组的批准不能自动延续到下一个分组。
2. **绝不对可能丢失的工作使用 `--force`。** 如果 worktree 存在未提交改动、未跟踪文件，或只存在于本地的提交，必须展示具体文件与提交记录，并单独发出明确确认问题（例如：“确认移除并丢弃这些改动吗？”）。笼统的“好，全删了吧”不能替代该明确确认。
3. **绝不触碰**主 worktree、你当前正在其中运行的 worktree，以及内部有活跃进程（如另一个 Claude Code / Agent 会话、编辑器、dev server）的 worktree。仅在报告中说明并跳过。
4. **绝不删除远端分支**（禁止 `git push --delete`、`git push origin :branch` 或调用 API 删远端）。远端分支不在本 skill 处理范围内；若看起来已过期，可在报告中顺带提及。
5. **删除本地分支是单独的下一步问题**，必须在 worktree 移除完成后再询问。移除 worktree 本身绝不删除其分支。
6. **动手前必须实时复核。** 对话期间仓库状态可能发生变化：移除某个路径前，立即针对该单一路径重跑一次盘点，若判定等级变差则立即停止。
7. **每次操作后必须校验**，并向用户汇报检查项。若某项校验失败，立即停止并告知用户；严禁换用更强硬的标志重试。

## 第 1 步：只读盘点（Inventory）

在仓库内任意位置运行内置脚本。该脚本本身不修改任何工作区或引用；`--fetch` 仅运行 `git fetch --prune`，以确保是否已合并/已推送的检查基于最新远端引用。若用户处于离线或按流量计费的网络环境下，先询问再决定是否加 `--fetch`；否则默认带上 `--fetch`。

```bash
bash "${CLAUDE_SKILL_DIR:-$HOME/.gemini/config/skills/worktree-cleaner}/scripts/worktree-inventory.sh" --fetch
```

如果脚本不在上述路径，也可在 `.claude/skills/worktree-cleaner/scripts/worktree-inventory.sh`（项目级安装）或 `~/.claude/skills/worktree-cleaner/scripts/worktree-inventory.sh`（用户级安装）查找。

常用参数：
- `--path <worktree>`：仅报告单个 worktree（用于第 6 条铁律的动手前复核；若路径不匹配会以退出码 3 报错，避免拼写错误被误判为空结果）。
- `--no-gh`：跳过 GitHub CLI（`gh`）的 PR 状态查询。
- `--repo <dir>`：指定检查其他仓库目录。
- fetch 过程不会弹出凭据输入提示；若鉴权失败，会输出 `fetch: FAILED`。

脚本会先打印头部信息（`default_branch`、fetch 是否成功、`gh` 与 `git merge-tree` 是否可用），随后为每个 worktree 输出一段状态块。核心字段说明如下：

| 字段 | 含义 |
|------|------|
| `modified_tracked`, `untracked_files`, `changed_paths` | 未提交的工作内容。存在这些内容时，`git worktree remove` 不加 `--force` 会拒绝删除。 |
| `ignored_local_files` | 被 gitignore 忽略但**非可再生产物**（已排除 `node_modules/`、`dist/`、`.venv/` 等依赖/构建/缓存）的本地文件或目录，例如 `.env`、`.dev.vars`、本地配置、密钥、`secrets/` 目录等。**`git worktree remove` 会毫无警告地删除 ignored 文件**，因此必须向用户明确展示。 |
| `commits_not_on_any_remote` | 从当前 worktree 的 HEAD 可达、但不在任何远端跟踪分支上的提交。若位于分支上，移除 worktree 后提交仍保留在分支里，但后续删分支会丢失；若处于 **detached HEAD**，则没有分支承载，移除 worktree 后这些提交会立刻变成游离不可达（脚本会标为 `AT_RISK`）。 |
| `git_error` | git 无法读取该 worktree（如 `.git` 文件损坏、`safe.directory` 归属问题、权限不足）。出现此字段时，该块其余信息均不可靠。 |
| `head_merged_into_default` | HEAD 是否为默认分支的祖先（常规 merge 或 fast-forward）。 |
| `content_already_in_default` | 将 HEAD 合入默认分支是否不会产生任何变更（通过 `git merge-tree` 判断）。这能识别 **squash merge 和 rebase merge**（提交 SHA 不同但内容已合入）。 |
| `pr` | 通过 `gh` 查询到的 `#N STATE url`，或 `none`；若 `gh` 不可用则为 `unknown`。 |
| `processes_inside` | 当前工作目录（cwd）位于该 worktree 内的运行中进程。 |
| `claude_session_hours_ago` | 该精确路径对应的 Claude Code 会话记录（`~/.claude/projects/<slug>/*.jsonl`）距今多少小时写入，或 `none`。空闲、暂停或归档的会话虽无活跃进程，但仍绑定着该 worktree；删掉会导致无法恢复会话。若不足 7 天，判定会提升为 `REVIEW`，需询问该会话是否已结束。 |
| `index_touched_hours_ago` | git 上次写入该 worktree index 距今的小时数，作为大致的“最近使用时间”参考。 |
| `locked`, `prunable` | 锁定原因，或 git 认为条目失效（目录已不存在）的原因。 |
| `created_by: claude-code` | 路径位于 `.claude/worktrees/` 下。 |

判定等级（Verdicts）：

| 判定 | 含义 | 建议操作 |
|------|------|----------|
| `SAFE` | 工作区干净、无会丢失的内容、未被占用。 | 建议移除（用户同意时可整组移除）。 |
| `REVIEW` | 大概率可删但有细节需过目：已推送但未进默认分支（PR 仍开启、未合并关闭、合并后又有新提交或状态未知）、最近 2 小时内有触碰、已锁定、包含子模块、存在 `ignored_local_files` 或出现 `git_error`。 | 展示具体原因，逐个询问。 |
| `AT_RISK` | 存在未提交改动、未跟踪文件或未合入默认分支的本地提交。 | 默认建议保留。可提议先 commit/push，或按铁律 2 单独明确确认。 |
| `IN_USE` | 有进程的工作目录在其中。 | **禁止移除**，告知用户具体进程信息。 |
| `STALE_ENTRY` | 目录已不存在且条目未锁定。 | 可 prune 清理该失效记录（无数据）。若目录缺失但处于锁定状态，会归为 `REVIEW`（可能在外接移动硬盘上），需先询问再 `git worktree unlock`。 |
| `PROTECTED` | 主 worktree、当前工作区或 bare 仓库。 | 永不列入可删除选项。 |

> `verdict` 只是脚本的汇总判断，**不代表授权**。请结合各字段核实；若发现异常（例如 `fetch: FAILED` 导致“未在任何远端”结论可能过时），需明确指出并下调可信度。

## 第 2 步：分级展示并询问

按判定等级分组展示一张紧凑清单，并附上每项的判断依据（使用用户语言）。示例：

```text
SAFE (3)
  .claude/worktrees/fix-login   branch worktree-fix-login   PR #812 MERGED   内容已在 origin/main
  ../app-wt-docs                branch docs-sweep           已合入 origin/main
  ../app-wt-old                 (detached)                  内容已在 origin/main

REVIEW (1)
  ../app-wt-api                 branch api-v2               已推送，PR #820 OPEN

AT_RISK (1)
  ../app-wt-spike               branch spike                2 个未提交文件，1 个仅本地提交

IN_USE (1)
  .claude/worktrees/stack       claude (pid 4121) 正在其中运行

STALE_ENTRY (1)
  ../app-wt-usb                 目录已不存在
```

然后按风险从低到高**每次只问一个问题**：先问“是否移除这 3 个 SAFE worktree？”（允许用户只选子集），再问 `STALE_ENTRY`，再逐个询问 `REVIEW` 项。对于 `AT_RISK`，默认建议保留并询问用户打算怎么处理；**绝不能把 `AT_RISK` 打包进群体确认问题中**。

如果用户赶时间，可以把 `SAFE` + `STALE_ENTRY` 合并询问，但问题中必须列出所有路径。

## 第 3 步：逐个移除 Worktree

按顺序处理每一个获批的 worktree：

1. **动手前复核**：执行 `bash "${CLAUDE_SKILL_DIR:-$HOME/.gemini/config/skills/worktree-cleaner}/scripts/worktree-inventory.sh" --path <path>`。如果判定结果比用户批准时更差（出现新改动或新进程），立即停止并重新询问。
2. **记录关键信息**：记下输出中的分支名和 `HEAD SHA`，后续校验和提供恢复命令都需要用到。对于有 `commits_not_on_any_remote > 0` 的 detached worktree（即使已按铁律 2 明确确认），先提议是否用 `git branch rescue-<name> <sha>` 抢救提交到分支。
3. **不带 `--force` 执行移除**：
   ```bash
   git worktree remove <path>
   ```
   - **已锁定（Locked）**：展示锁定原因，询问是否解锁（`git worktree unlock <path>`，然后再 remove）。不要使用 `remove -f -f`。
   - **因修改/未跟踪文件被拒**：说明状态刚发生变化或盘点漏检。展示 `git -C <path> status --short` 并回到用户重新确认。仅在按铁律 2 明确点名将丢失哪些文件并获同意后，才可使用 `--force`。
   - **包含子模块（Submodules）**：即使干净，git 也要求 `--force`。先展示 `git -C <path> submodule status` 并明确征得同意。
   - **`git_error`（`.git` 文件损坏）**：即便加 `--force`，`git worktree remove` 也会拒绝。向用户展示该目录里有什么文件；仅在用户批准后直接删除该目录，再用 `git worktree prune` 清理记录。
4. **三重校验**：
   ```bash
   git worktree list --porcelain | grep -Fx "worktree <path>"   # <path> 需与盘点输出完全一致；必须无输出
   test ! -e "<path>" && echo "dir gone"
   git rev-parse --verify --quiet "refs/heads/<branch>"           # 必须仍输出 <sha>（detached 模式跳过此项）
   ```
   向用户汇报校验结果。如果目录依然存在（例如被其他程序占用文件锁），如实告知；未经询问绝不执行 `rm -rf`。

对于 `STALE_ENTRY`（目录已不存在）：可用 `git worktree remove <path>` 单独清除该条记录；`git worktree prune --dry-run -v` 可预览所有失效条目，`git worktree prune -v` 会清理全部失效条目，因此仅在用户批准清理所有失效条目时才使用 `prune -v`，并用 `git worktree list --porcelain` 校验。

## 第 4 步：单独询问是否删除本地分支

在 worktree 移除完成后，再单独询问是否删除对应的本地分支，并再次列出依据：

- **已合入默认分支**：`git branch -d <branch>` 可直接成功。
- **Squash / rebase 合入**（`content_already_in_default: yes` 但 `head_merged_into_default: no`）：`git branch -d` 会因提交历史不同而拒绝。向用户说明内容已合入默认分支，并在使用 `git branch -D <branch>` 前明确征求同意。注意：仅凭 PR 显示 MERGED 不够，合并后可能又推过新提交——仅当两个 `*_default` 字段之一为 `yes` 时才可提议 `-D`。
- **两者皆否**：建议保留分支。若用户仍执意删除，必须警告 `commits_not_on_any_remote` 中的提交此后只能通过 `reflog` 找回，且必须获得明确确认。

删除前，先告知用户恢复命令：`git branch <branch> <sha>`。删除后，校验 `git rev-parse --verify --quiet refs/heads/<branch>` 应无输出。

绝不删除远端分支——即便用户的措辞像是在让你一起删，也要说明这超出本 skill 范围，如有需要可把删除命令发给用户自己执行。

## 第 5 步：输出最终报告

不加 `--fetch` 重跑一次盘点脚本，并总结输出：

- 已移除的 worktree（路径、分支、SHA）以及已删除的本地分支（每条附带恢复命令）。
- 保留的 worktree 及原因（`AT_RISK`、`IN_USE` 或用户拒绝移除）。
- 任何未通过的校验项。
- 最终的 `git worktree list` 输出。

## 备注

- `content_already_in_default`（squash-merge 检测）需要 **Git 2.38+**；更旧版本的 git 会报 `n/a`，此时 squash-merged 的 worktree 会显示为 `AT_RISK` 或 `REVIEW`，遇到时需向用户说明。
- `gh` 为可选工具。若未安装，PR 状态会显示为 `unknown`，已推送但未进默认分支的 worktree 会停留在 `REVIEW`。
- 进程检测基于 `lsof`（macOS、多数 Linux）或 `/proc`，无法看到挂载同一目录的其他容器、虚拟机或远程机器中的进程：如果用户也在其他环境跑过会话，移除近期动过的 worktree 前需先向用户确认。
- 脚本兼容 macOS 自带的 bash 3.2。
- 如果用户同时使用 Claude 桌面端自带的 worktree 清理功能，提醒不要对同一批 worktree 同时操作；若桌面端中途清理过，需重新运行盘点。
- 在自动模式下，由于需要执行脚本文件而非单条 git 命令，首次运行盘点脚本可能需要用户批准一次。
