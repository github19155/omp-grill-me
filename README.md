# Grill Me for Oh My Pi

[中文](#中文) · [MIT](LICENSE) · [Upstream skills](https://github.com/mattpocock/skills)

Turn a rough idea into a set of decisions before writing code. This unofficial [Oh My Pi](https://github.com/can1357/oh-my-pi) adaptation of Matt Pocock’s **Grill Me** uses OMP’s native `ask` UI and plan review. It ships Markdown skills only, with no runtime scripts or dependencies.

## Install

With Git and OMP on your PATH:

```sh
omp plugin install github:github19155/omp-grill-me
```

Start a new OMP session and try:

```text
/skill:grill-me Design a focus timer. Help me decide how breaks and session history should work.
```

To capture project vocabulary and architectural decisions as you go, use `/skill:grill-with-docs` instead. In a writable session this can update `GLOSSARY.md` and offer decision records under `docs/adr/` **during** the interview. Choose `/skill:grill-me` for discussion without those edits.

## How a round works

- Independent questions arrive together, without a fixed limit. Yes/no rounds use swipe cards. Mixed rounds use a single form with choices and free text. Without `ask`, the interview runs in chat.
- Decline session history and you skip the retention questions. Accept breaks and the next round can ask how long they last. Skipped decisions stay open.
- The agent checks project facts directly before asking you. Larger independent investigations follow OMP’s delegation rules.
- When the branches are settled, review the scope, decisions, trade-offs and acceptance criteria. In normal mode, keep the summary (default), revisit a decision, or explicitly approve implementation. In Plan Mode, OMP’s own review is the only approval step.

## Manage

```sh
omp skill list --json
omp plugin upgrade omp-grill-me
omp plugin uninstall omp-grill-me
```

Already installed the upstream skills? Check `filePath` in the skill list. The two manual commands load `grilling` and, for the docs variant, `domain-modeling`. If another copy owns one of these names, remove the duplicate from discovery or adjust your custom skill directories before starting a new session.

## 中文

这是 Matt Pocock 的 Grill Me 在 Oh My Pi 上的非官方适配版。只包含 Markdown 技能，不需要安装额外的运行时依赖。

按上面的 [Install](#install) 命令安装，重新打开 OMP 后试试：

```text
/skill:grill-me 我想做一个专注计时器，帮我推敲休息流程和历史记录。
```

每轮一次问完当前能独立决定的问题。纯是非题用滑动卡片，混合题用单选、多选和自由输入表单。没有 `ask` 时改用文字访谈。比如选了「安排休息、不保留历史」，下一轮会追问休息时长，跳过记录保存期限。

普通模式收尾时，默认只保留结论，也可以继续讨论或明确批准实施。计划模式直接使用 OMP 原生审批，不重复弹窗。

需要边讨论边记录术语和架构决策时，用 `/skill:grill-with-docs`。在可写模式下，它会在访谈过程中更新 `GLOSSARY.md`，并按需提议写入 `docs/adr/`。只想讨论时用 `/skill:grill-me`。

如果装过上游同名技能，用 `omp skill list --json` 检查四个技能的 `filePath`，避免自定义目录中的旧版覆盖插件。更新和卸载命令见 [Manage](#manage)。

## Credits

Adapted from [mattpocock/skills at a496f55](https://github.com/mattpocock/skills/tree/a496f5513d4a4cf889bc48e189e579f4b0bdf6aa) under the [MIT License](LICENSE). The interview method, domain modeling guidance and templates are Matt Pocock’s work. This adaptation adds OMP skill routing, native forms, delegation guidance and the review handoff.
