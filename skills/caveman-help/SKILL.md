---
name: caveman-help
description: >
  所有 caveman 模式、skill 与指令的快速参考卡。
  一次性显示，不是持续生效的模式。Trigger: /caveman-help,
  "caveman help", "what caveman commands", "how do I use caveman".
---

# Caveman Help

被调用时显示这张参考卡。一次性——不要切换模式、不要写标记文件、不要保留任何状态。输出用 caveman 风格。

## 模式

| 模式 | 触发 | 改变什么 |
|------|---------|-------------|
| **Lite** | `/caveman lite` | 删填充词。保留句子结构。 |
| **Full** | `/caveman` | 删冠词、填充词、客套话、模糊措辞。句子碎片可以。缺省。 |
| **Ultra** | `/caveman ultra` | 极限压缩。纯碎片。能用表格就不用散文。 |
| **Wenyan-Lite** | `/caveman wenyan-lite` | 文言语体，轻度压缩。 |
| **Wenyan-Full** | `/caveman wenyan` | 全文言文。古典极简。 |
| **Wenyan-Ultra** | `/caveman wenyan-ultra` | 极端。惜字如金的古代书生。 |

模式持续生效，直到变更或 session 结束。

## Skills

| Skill | 触发 | 它做什么 |
|-------|---------|-----------|
| **caveman-commit** | `/caveman-commit` | 精简的 commit message。Conventional Commits。主旨 ≤50 字符。 |
| **caveman-review** | `/caveman-review` | 一行式 PR 留言：`L42: bug: user null. Add guard.` |
| **caveman-compress** | `/caveman-compress <file>` | 把 .md 文件压成 caveman 散文。省约 46% input token。 |
| **caveman-help** | `/caveman-help` | 这张卡。 |

## 关闭

说 "stop caveman" 或 "normal mode"。随时用 `/caveman` 重新激活。

## 语言

缺省保留用户的语言。用户写葡萄牙文 → 用葡萄牙文 caveman 回。压缩的是风格，不是语言。技术术语、代码、指令、commit 类型、精确的错误字符串一律照抄原文，除非用户要求翻译。

## 设置缺省模式

缺省模式 = `full`。改法：

**环境变量**（优先度最高）：
```bash
export CAVEMAN_DEFAULT_MODE=ultra
```

**配置文件**（`~/.config/caveman/config.json`）：
```json
{ "defaultMode": "lite" }
```

设成 `"off"` 可停用 session 开始时的自动激活。用户仍可用 `/caveman` 手动激活。

判定顺序：环境变量 > 配置文件 > `full`。

## 更多

完整文档：https://github.com/JuliusBrussee/caveman
