---
name: project-understanding-and-code-review
description: Understand unfamiliar software projects, trace features through real entry points, and review code changes for correctness, necessary safeguards, and redundant logic. Use for codebase walkthroughs, bug analysis, pull request reviews, focused design discussions, and drafting findings in plain English or Chinese.
---

# Project Understanding and Code Review

Answer the question at hand in terms the reader can use. Keep the project's names for its components, commands, fields, and states. Match the user's requested depth and tell them what the evidence shows.

## Understand the project

- For an overview, find the intended users, main entry points, and runtime configuration. Follow one common operation from its input to its result and use it to explain how the relevant components work together.
- For a feature or bug, start at the page, CLI command, API, or caller that actually uses it. Follow the input, the code that acts on it, the data it writes, and the result the user sees. Check which settings and records the running path reads when defaults, existing data, deployment, or account changes affect the answer.
- If the user gets stuck on one distinction, show it through one example and keep the same actors and values as the explanation continues. Give a short version they can say themselves if they ask. State what the documentation, code, or test supports and label proposals and inferences accordingly.

## Review a change

- Establish the current change and its baseline. Collect the context you need from real callers, interface contracts, runtime settings, tests, and relevant history. When a dependency determines the behavior, use documentation for the version the project uses.
- Check that the change works through normal entry points and handles supported older data, retries, and partial failures where they matter. Use the relevant sections of the [review guides](references/review-guides.md) and add checks for risks that arise from the project's own behavior.
- Report failures reachable through supported use. Distinguish a regression from existing behavior and an unresolved assumption. Read the evidence yourself when it is available. Ask a concrete question when a missing fact changes the verdict. Prefer existing tests or a focused test that exercises the affected entry point and checks an observable result.

### HERO Anti-OverDefense

- **Hashing.** Keep digest checks required by a data integrity contract. In other cases, add a digest when it saves meaningful work and the result changes the next action.
- **Edge cases.** Judge reachability from the project's inputs, interfaces, real data, and threat model. Report uncommon failures that the project can actually encounter.
- **Rubrics.** Run a check when a specific result would change the review or the fix. Reuse valid evidence and focus verification on the path that changed.
- **Overbuild.** Find who calls each new wrapper, fallback, compatibility branch, or extra query. Recommend the smallest change that satisfies the current behavior and preserves existing contracts.

Keep the project's required authorization, integrity, migration, and verification checks. HERO is on by default for technical reviews. `HERO: off` suspends it for the current task. `HERO: on` resumes it. [HERO rules](https://github.com/wanshuiyin/HERO-Anti-OverDefense/blob/main/RULES.md)

## Write findings people can act on

- Use one concern per comment. Give the condition, the code's action, and the consequence in a logical order. Identify the actor when it changes. Use established terms and concrete verbs. Name the actual component or field when a pronoun would be ambiguous.
- State confirmed behavior directly. Ask one specific question if the answer depends on an unresolved condition. If the user wants questions only, include the scenario and evidence in the question. Anchor line comments to the relevant code. When recommending a fix, name the affected path and a result that would show it works.
- Use English by default. Follow the requested language and the target project's conventions. For Chinese comments, use [the Chinese writing guide](references/writing-in-chinese.md). For examples of common tasks, see [examples](references/examples.md).

## Connect the review to the work

- When the user asks for the first PR, choose a change that can be merged, deployed, and verified on its own. Explain the result that a user can observe.
- Write issue and PR titles that name the actual change and follow project conventions. Keep descriptions plain. Report which behavior was verified and where, whether in local tests, a simulated integration, CI, or a live environment. Include public evidence that helps someone reproduce the result and remove private data.
- Provide the complete draft when the user asks to review it. Publish a comment only when the user authorizes it. Use the approved wording and verify the published text and its location.
