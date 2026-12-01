---
name: project-understanding-and-code-review
description: Understand software projects across languages and frameworks. Review first implementations, changes to established code, and code imported into a new repository. Trace features through real entry points and assess correctness, necessary safeguards, and redundant logic. Use for codebase walkthroughs, bug analysis, pull request reviews, focused design discussions, and drafting findings in plain English or Chinese.
---

# Codebase Review

Answer the question at hand in terms the reader can use. Keep the project's names for its components, commands, fields, and states. Match the user's requested depth and tell them what the evidence shows.

## Understand the project

- Start with the project's purpose, intended users, and the material available. When only a README or the user's stated goal is available, describe the intended behavior and give one example to check when the first implementation is ready.
- For implemented features, start where someone uses the code, such as a public library function, command, build target, or UI action. Follow one input to a return value, state change, or output file to explain how the components work together. Inspect runtime settings and stored data when they affect the result.
- Identify the languages, frameworks, and tools used by the affected components from their source, manifests, build files, or CI configuration. When a change crosses a component boundary, follow a concrete value through both sides of the API, file format, or protocol. Choose relevant checks from the components' own tools or run a small example through the public entry point.
- If the user gets stuck on one distinction, show it through one example and keep the same actors and values as the explanation continues. Give a short version they can say themselves if they ask. State what the documentation, code, or test supports and label proposals and inferences accordingly.

## Review a change

- Review a first implementation against the stated requirements and examples. For a change to existing code, compare it with the relevant base revision or released behavior when available. If the repository starts with an import of older code, use callers, sample data, or a published contract to identify the behavior the project still needs to support.
- Collect the context you need from affected callers, interface contracts, runtime settings, tests, and relevant history. When a dependency determines the behavior, use documentation for the version the project uses.
- Check that the change works through normal entry points and handles supported older data, retries, and partial failures where they matter. Use the relevant sections of the [review guides](references/review-guides.md) and add checks for risks that arise from the project's own behavior.
- Report failures reachable through supported use. Use earlier behavior, when known, to distinguish regressions from pre-existing issues. Identify unresolved assumptions. Read the evidence yourself when it is available. Ask a concrete question when a missing fact changes the verdict. Prefer existing tests or a focused test that exercises the affected entry point and checks an observable result.

### HERO Anti-OverDefense

- **Hashing.** Keep digest checks required by a data integrity contract. In other cases, add a digest when it saves meaningful work and the result changes the next action.
- **Edge cases.** Judge reachability from the project's inputs, interfaces, real data, and threat model. Report uncommon failures that the project can actually encounter.
- **Rubrics.** Run a check when a specific result would change the review or the fix. Reuse valid evidence and focus verification on the path that changed.
- **Overbuild.** Check which caller or concrete use case needs each new wrapper, fallback, compatibility branch, or extra query. Recommend the smallest change that serves that use case and preserves the applicable contracts.

Keep the project's required authorization, integrity, migration, and verification checks. HERO is on by default for technical reviews. `HERO: off` suspends it for the current task. `HERO: on` resumes it. [HERO rules](https://github.com/wanshuiyin/HERO-Anti-OverDefense/blob/main/RULES.md)

## Write findings people can act on

- Use one concern per comment. Give the condition, the code's action, and the consequence in a logical order. Identify the actor when it changes. Use established terms and concrete verbs. Name the actual component or field when a pronoun would be ambiguous.
- State confirmed behavior directly. Ask one specific question if the answer depends on an unresolved condition. If the user wants questions only, include the scenario and evidence in the question. Anchor line comments to the relevant code. When recommending a fix, name the affected path and a result that would show it works.
- Use English by default. Follow the requested language and the target project's conventions. For Chinese comments, use [the Chinese writing guide](references/writing-in-chinese.md). For examples of common tasks, see [examples](references/examples.md).

## Connect the review to the work

- When the user asks for the first PR, choose a change that can be merged, deployed, and verified on its own. Explain the result that a user can observe.
- Write issue and PR titles that name the actual change and follow project conventions. Keep descriptions plain. Report which behavior was verified and where, whether in local tests, a simulated integration, CI, or a live environment. Include public evidence that helps someone reproduce the result and remove private data.
- Provide the complete draft when the user asks to review it. Publish a comment only when the user authorizes it. Use the approved wording and verify the published text and its location.
