# caveman-commit

精简的 Conventional Commits。讲“为什么”，不讲“做了什么”。

## 这个 skill 做什么

以 Conventional Commits 格式产生 commit message。主旨 ≤50 字符，硬上限 72。祈使语气。只有在“为什么”不够明显、或有 breaking change 时才写 body。不加 AI 署名、不写“this commit does X”、项目没在用就不放 emoji。breaking change、安全性修补、数据迁移、revert 这四种一律要写 body——未来调试的人需要这些脉络。

只输出消息本身。不 stage、不 commit、不 amend。

## 怎么调用

```
/caveman-commit
```

也会被 "write a commit"、"commit message"、"generate commit" 这类说法触发。

## 输出范例

Diff：添加用户个人文件的 endpoint。

```
feat(api): add GET /users/:id/profile

Mobile client needs profile data without the full user payload
to reduce LTE bandwidth on cold-launch screens.

Closes #128
```

Diff：破坏兼容性的 API 改名。

```
feat(api)!: rename /v1/orders to /v1/checkout

BREAKING CHANGE: clients on /v1/orders must migrate to /v1/checkout
before 2026-06-01. Old route returns 410 after that date.
```

## 延伸阅读

- [`SKILL.md`](./SKILL.md) — 给 LLM 看的完整指示
- [Caveman README](../../README.md) — repo 总览
