# caveman-review

一行式 PR 留言。位置、问题、修法。不清嗓子。

## 这个 skill 做什么

以 `L<line>: <severity> <problem>. <fix>.` 格式产生 code review 留言。一个发现一行。严重度 emoji：🔴 bug、🟡 risk、🔵 nit、❓ 问题。删掉 "I noticed that..."、模糊措辞，以及覆述 diff 已经写明的内容。保留精确行号、反引号包住的 symbol，以及具体修法。

自动切回清楚模式：遇到 CVE 等级的安全性发现、架构层面的歧见，以及作者需要知道“为什么”的带人情境时，放下精简模式。其余部分再恢复精简。

只产出留言——不按 approve、不 request changes、不跑 linter。

## 怎么调用

```
/caveman-review
```

也会被 "review this PR"、"code review"、"review the diff" 触发。

## 输出范例

```
L42: 🔴 bug: user can be null after .find(). Add guard before .email.
L88-140: 🔵 nit: 50-line fn does 4 things. Extract validate/normalize/persist.
L23: 🟡 risk: no retry on 429. Wrap in withBackoff(3).
L107: ❓ q: why drop the cache here? Reads on next request will miss.
```

## 延伸阅读

- [`SKILL.md`](./SKILL.md) — 给 LLM 看的完整指示
- [Caveman README](../../README.md) — repo 总览
