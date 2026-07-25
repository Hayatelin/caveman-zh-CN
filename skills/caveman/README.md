# caveman

像聪明原始人说话。脑子一样好，token 少很多。

## 功能

把每一则模型回复压缩成 caveman 式散文。删掉冠词、填充词、客套话、模糊措辞。技术细节、代码区块、错误字符串、符号全部原样保留。实测砍掉 65% 输出 token，正确性不打折。模式整个 session 持续生效，直到变更或停止。

六个强度等级：

| 等级 | 改变什么 |
|-------|-------------|
| `lite` | 删填充词与模糊措辞。句子维持完整。专业但紧凑。 |
| `full` | 缺省。删冠词，允许碎片，用短同义词。 |
| `ultra` | 纯碎片。缩写（DB、auth、fn）。用箭头表因果。 |
| `wenyan-lite` | 文言语体，轻度压缩。 |
| `wenyan-full` | 最大化文言文。字数减 80-90%。 |
| `wenyan-ultra` | 极限文言压缩。 |

自动切回清楚模式：遇到安全性警告、不可逆操作确认、碎片歧义可能导致误读的多步骤流程、以及用户重复同一个问题时，caveman 会切回正常散文。清楚的部分讲完就恢复。

## 如何激活

```
/caveman              # full 模式（缺省）
/caveman lite         # 较轻度压缩
/caveman ultra        # 极限压缩
/caveman wenyan       # 文言文
stop caveman          # 回到正常散文
```

## 输出范例

问题：“Why does my React component re-render?”

正常散文：
> Your component re-renders because you create a new object reference each render. Wrapping it in `useMemo` will fix the issue.

Caveman（full）：
> New object ref each render. Inline object prop = new ref = re-render. Wrap in `useMemo`.

Caveman（ultra）：
> Inline obj prop → new ref → re-render. `useMemo`.

## 延伸阅读

- [`SKILL.md`](./SKILL.md) — 给 LLM 读的完整指示
- [Caveman README](../../README.md) — repo 总览、安装、benchmark
