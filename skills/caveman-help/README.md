# caveman-help

快速参考卡。一次性显示，不切换模式。

## 这个 skill 做什么

印出一张小抄，涵盖所有 caveman 模式、同家族的 skill、关闭方式，以及如何用环境变量或配置文件设置缺省模式。一次性显示——不会切换目前模式、不会写标记文件、不保留任何状态。忘记 slash command 时就用它。

## 怎么调用

```
/caveman-help
```

也会被 "caveman help"、"what caveman commands"、"how do I use caveman" 触发。

## 输出范例

```
Modes:
  /caveman              full (default)
  /caveman lite         lighter
  /caveman ultra        extreme
  /caveman wenyan       classical Chinese

Skills:
  /caveman-commit       terse Conventional Commits
  /caveman-review       one-line PR comments
  /caveman-stats        session token savings

Deactivate:
  "stop caveman" or "normal mode"
```

## 延伸阅读

- [`SKILL.md`](./SKILL.md) — 完整参考卡
- [Caveman README](../../README.md) — repo 总览
