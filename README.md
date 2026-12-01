# Codebase Review

[简体中文](README.zh-CN.md)

A Codex skill for understanding projects and reviewing code changes. Explore an open-source library, command-line tool, or application by tracing an operation from its entry point to the result users see.

For a new project, the skill works through a use case from the README or the user's requirements, then checks the first implementation against it. For existing code, it checks how a change affects current callers and previously saved data, even if the code has just moved into a new repository. When a change spans languages or frameworks, it follows both sides of the interface and uses each component's own build and test tools.

## Install

Paste this into Codex.

```text
Use $skill-installer to install https://github.com/Jinghao-coding/codebase-review/tree/main/skills/project-understanding-and-code-review
```

Restart Codex after installation. Select **Codebase Review** from the skill picker or type `$project-understanding-and-code-review`.

## Try it

- **Understand a feature.** “When I click Export, what generates the file and how does the page know it is ready?”
- **Review a first implementation.** “This is the first commit of a parser library. Does the README example work through the public API?”
- **Review a change across languages.** “A Rust CLI writes reports that a Python package reads. Can the updated reader still read the IDs in an old report without dropping their leading zeros?”

The skill uses English by default. Ask for Chinese when you want Chinese explanations or review comments. [Chinese review examples](skills/project-understanding-and-code-review/references/writing-in-chinese.md)

## Example review comment

> The worker marks the export complete before deleting the temporary file. If deletion fails, the next attempt skips the completed export and leaves the file on disk. Let the cleanup step retry even after the export is marked complete.

## Review approach

HERO is on by default. It asks whether a safeguard addresses a failure the project can encounter, whether a test would catch it, and which caller or use case needs a new branch or helper. Use `HERO: off` to skip those checks for the current task. [HERO Anti-OverDefense](https://github.com/wanshuiyin/HERO-Anti-OverDefense/blob/main/RULES.md)

[Review guide](skills/project-understanding-and-code-review/references/review-guides.md) · [More examples](skills/project-understanding-and-code-review/references/examples.md) · [Apache-2.0 license](LICENSE)
