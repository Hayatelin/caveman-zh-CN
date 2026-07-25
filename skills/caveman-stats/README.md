# caveman-stats

真实的 session token 帐单。不是 AI 估的。

## 这个 skill 做什么

直接读取目前的 Claude Code session log，反馈实际的 input／output token 用量，以及对照非 caveman 基准线的估算节省量。数字来自磁盘上的 JSONL session log——模型本身不计算也不估算。输出由 `caveman-mode-tracker` hook 注入，它拦截 `/caveman-stats`，并把格式化好的统计数据当作 blocked-decision 的 reason 返回。

每次运行也会写入一个累计节省量的 suffix 文件，供 statusline 徽章使用（`⛏ 12.4k`）。

## 怎么叫用

```
/caveman-stats
```

## 输出范例

```
Session: 47 turns
Input:   12,304 tokens
Output:   3,891 tokens (caveman)
Baseline: 11,247 tokens (estimated without caveman)
Saved:    7,356 tokens (~65%)
```

## 延伸阅读

- [`SKILL.md`](./SKILL.md) — hook 契约与运作机制
- [Caveman README](../../README.md) — repo 总览
