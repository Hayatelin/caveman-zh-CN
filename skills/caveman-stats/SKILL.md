---
name: caveman-stats
description: >
  显示目前 session 的实际 token 用量与估算节省量。
  直接读 Claude Code 的 session log——不是 AI 估的。
  输入 /caveman-stats 时触发。输出由 mode-tracker hook 注入；
  模型本身不计算这些数字。
---

这个 skill 由 `hooks/caveman-stats.js` 提供（在 `/caveman-stats` 时由 `hooks/caveman-mode-tracker.js` 读取）。这个 skill 触发时模型不需要做任何事——hook 会返回 `decision: "block"`，并把格式化好的统计数据当作 reason。用户会立刻看到数字。
