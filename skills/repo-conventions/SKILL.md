---
name: repo-conventions
description: IM 设计学习笔记仓库的通用约定：与远端同步、git 提交与推送、路径写法、构建和本机 shell 的坑。收集、翻译、分析各阶段都适用；开始任何一项工作前读一遍，并先 git pull 与远端同步。
---

# 仓库通用约定

收集（`skills/collect-sources/`）、分析（`skills/analyze/`）只写各自阶段的流程；几个阶段都会遇到的约定写在这里。新发现的通用经验也写在这里，不写进某台机器的本地记忆：用户会在不同机器上、用不同用户操作仓库（用户 2026-11-14 决定）。

本文件由 `learning-personal-agent` 的同名 skill 精简而来，保留结论，省去当时的事故记录。

## 开工前先同步远端

- 每次开始工作前先 `git pull --ff-only`，再读 `progress.md`、跑 `inventory.py --new` 或收集脚本。别的会话可能已经在远端做完了同一件事，本地落后时看到的都是旧状态，整轮工作会白做。
- `git pull --ff-only` 失败时不要硬拉，先看原因：
  - 本地有未推送的提交（`git log --oneline @{u}..HEAD` 不为空）：用 `git log --oneline HEAD..@{u}` 看远端多了什么，告诉用户；不替别的会话 rebase、merge 或推送它们的提交。
  - 工作目录里有别的会话未提交的改动：不 stash，改用下面的临时 worktree 做法，从 `origin/main` 开工。
- 同步之后看最近有没有同一产品（或主题）的提交：`git log --oneline -20 | grep <product>`，以及 `progress.md` 里该产品的日期。已经有人做了或正在做，就停下告诉用户。

## 提交与推送

- 内容工作直接在 `main` 上提交、推送。提交信息用「阶段: 内容」格式，如 `collect: slack 5 篇`、`analysis: slack 总览与 11 个主题`、`analyze: progress.md 记入…`、`skills: …`。资料页的修改与分析页、进度文件分开提交。
- `git add` 写具体路径，不用 `git add -A`、`git commit -a`，以免把别的会话未提交的文件一起提交。
- **推送被拒（non-fast-forward）时先 fetch 再 rebase：**
  1. `git fetch`，用 `git log --oneline HEAD..@{u}` 和 `git diff --stat HEAD...@{u}` 看远端多了什么；
  2. 确认远端改动与本次改动的文件不重叠后，`git rebase @{u}` 再推送；不用 merge，不用 force；有重叠时停下来告诉用户；
  3. 分析阶段 rebase 之后，重新运行 `inventory.py product <product> --new`：远端新收的 industry 资料可能涉及正在分析的产品；
  4. 报告里告诉用户远端有并行提交。
- **工作目录里有别的会话未提交的改动时，不 stash、不 rebase，改用临时 worktree：** `git fetch` 后 `git worktree add -b <分支> <临时目录>/wt origin/main`，在里面工作，最后 `git push origin HEAD:main`。worktree 里构建要补两个链接：`ln -s <仓库>/node_modules node_modules`，以及在 worktree 的上一级建 `docsy`，指向仓库旁边的 `../docsy`（`docsy.work` 用相对路径引用它）。
- **丢弃自己的提交用 `git reset --keep`，不用 `--hard`。** 重置前先看 `git status --short` 和 `git log --oneline @{u}..HEAD`，只有确认提交全是自己的、工作区没有别人的文件时才重置。`--hard` 会冲掉别的会话未暂存的改动，无法从 git 找回。
- 等别的会话推送时，按「工作区干净、`git rev-list --count origin/main..HEAD` 为 0、远端有某条提交信息」判断，不按提交哈希判断：对方 rebase 后哈希会变。

## 路径

- 不在 skill、任务说明、脚本里写死 home 路径。写 `$HOME/...` 或相对仓库根目录的路径；Python 脚本里用 `os.path.expanduser("~")`，或从脚本自身位置推出仓库根目录（用户 2026-11-14 决定）。
- 临时文件放会话的临时目录（scratchpad），不放进仓库。并行的子 agent 共用同一个临时目录，文件名要带上区分用的前缀。

## 构建

- `npm run build` 报 `binary with name "npx" not found` 时，先看 `node_modules/` 在不在。报错来自 Hugo 的 PostCSS 管道，在仓库根目录跑 `npm install` 后重跑即可；`node_modules/` 不进仓库。

## 本机 shell 的坑

取决于机器配置，换机器后不一定成立；遇到新的差异就补在这里。

- **临时函数别用一两个字母的名字。** zsh profile 把 `g` 等短名字定义成了别名，写 `g(){ ...; }` 会解析失败，整条命令都不执行。用 `chk`、`vrf` 这类名字。
- **`grep` 是 ugrep。** 带长上下文的中文正则会超出复杂度限制；核对用 `/usr/bin/grep` 或 Python。
- **未加引号的通配符没有匹配时，zsh 会报 `no matches found`，该命令不执行。** `--include=*.html` 这类参数要加引号：`'--include=*.html'`（2026-12-16 初始化本仓库时遇到）。
- **单独的 `=` 开头的词会被展开。** `echo ===` 会报 `not found`，写 `echo ---` 或加引号。
- **变量别叫 `path`、`cdpath`、`fpath`、`manpath`。** zsh 的 `path` 与 `PATH` 绑定，赋值后所有命令都找不到。用 `pth`、`url_path` 这类名字。
- **变量不按空格拆开。** 「解释器 + 脚本路径」要分别存成两个变量。
