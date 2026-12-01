# Codebase Review

[简体中文](README.zh-CN.md)

A Codex skill for understanding unfamiliar code and reviewing changes. Ask it to trace a feature from the UI, CLI, or API to its result, or to review a pull request using the affected callers, configuration, and tests.

## Install

Paste this into Codex.

```text
Use $skill-installer to install https://github.com/Jinghao-coding/codebase-review/tree/main/skills/project-understanding-and-code-review
```

Restart Codex after installation. Select **Codebase Review** from the skill picker or type `$project-understanding-and-code-review`.

## Try it

- **Understand a feature.** “When I click Export, what generates the file and how does the page know it is ready?”
- **Review a change.** “Review this PR. If the server writes to the database and the client times out, can a retry repeat the write?”

The skill uses English by default. Ask for Chinese when you want Chinese explanations or review comments. [Chinese review examples](skills/project-understanding-and-code-review/references/writing-in-chinese.md)

## Example review comment

> The worker marks the export complete before deleting the temporary file. If deletion fails, the next attempt skips the completed export and leaves the file on disk. Let the cleanup step retry even after the export is marked complete.

## Review approach

HERO is on by default. It asks whether a safeguard addresses a failure the project can encounter, whether a test would catch it, and whether a new branch or helper serves a real caller. Use `HERO: off` to skip those checks for the current task. [HERO Anti-OverDefense](https://github.com/wanshuiyin/HERO-Anti-OverDefense/blob/main/RULES.md)

[Review guide](skills/project-understanding-and-code-review/references/review-guides.md) · [More examples](skills/project-understanding-and-code-review/references/examples.md) · [Apache-2.0 license](LICENSE)
