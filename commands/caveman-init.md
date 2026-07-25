---
description: 把常驻的 caveman 激活规则放进目前的 repo，让每个 IDE agent 都吃得到
argument-hint: "[--dry-run|--force] [--only <agent>]"
---

把各家的 caveman 规则文件（Cursor、Windsurf、Cline、Copilot、AGENTS.md）写进目前的 repo，然后反馈结果。

怎么运行 init 脚本——挑第一个适用的：

1. 若目前 repo 里存在 `src/tools/caveman-init.js`（代表你人在 caveman 的 checkout 内），运行：`node src/tools/caveman-init.js $ARGUMENTS`
2. 否则下载并运行独立脚本（它是自足的，支持 stdin 运行）：`curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/src/tools/caveman-init.js | node - $ARGUMENTS`

若用户没有传 `--force`，先用 `--dry-run`，这样才不会默默盖掉既有的规则文件。
