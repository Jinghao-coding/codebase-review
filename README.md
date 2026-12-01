# Project Understanding and Code Review

[简体中文](README.zh-CN.md)

A Codex skill for reading unfamiliar codebases, following how features work, and reviewing changes against real behavior. It collects the context a review needs and writes findings that a developer can understand and act on.

## Install in Codex

Use this request in Codex.

> Use $skill-installer to install https://github.com/Jinghao-coding/project-understanding-and-code-review/tree/main/skills/project-understanding-and-code-review

For a manual install, copy the [skill directory](skills/project-understanding-and-code-review) into your configured skills directory. Keep its `references` folder with `SKILL.md`.

## Use it

- `$project-understanding-and-code-review Explain what happens from clicking Export to seeing the finished file.`
- `$project-understanding-and-code-review Review this change. Trace the real callers and check what happens when an operation only partly succeeds.`
- `$project-understanding-and-code-review 帮我理解这段代码。用中文写评审意见，先给我看原文。`

The skill follows a real entry point through its callers, configuration, data, and result. For reviews, it checks what the change breaks, which safeguards the project needs, and whether tests exercise the affected path. HERO is on by default for technical reviews. Use `HERO: off` to suspend it for the current task or `HERO: on` to resume it.

English is the default. The skill can also write in natural Chinese and match the language and terms used by the target project.

## A review comment

> The worker marks the export complete before it deletes the temporary file. If deletion fails, the retry sees the completed status and returns. The file stays on disk.

## References

- [Review guides](skills/project-understanding-and-code-review/references/review-guides.md) cover tests, permissions, recovery, and language-specific checks.
- [Examples](skills/project-understanding-and-code-review/references/examples.md) show how to explain a feature and write a finding.
- [中文评审写法](skills/project-understanding-and-code-review/references/writing-in-chinese.md) covers sentence structure, word choice, and examples.

## License and credits

Available under the [Apache License 2.0](LICENSE). The skill adapts the four review categories from [HERO Anti-OverDefense](https://github.com/wanshuiyin/HERO-Anti-OverDefense/blob/main/RULES.md). The review guide links to additional sources.
