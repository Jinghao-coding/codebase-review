# 代码审查

[English](README.md)

一个用来读懂项目、审查代码改动的 Codex 技能。阅读开源库、命令行工具或应用时，它可以从功能入口追到调用方最终得到的结果。

如果项目刚起步，这个技能会先根据 README 或用户的需求梳理一个用例，再用它核对第一版实现。审查已有代码时，即使代码刚迁入新仓库，它也会查哪些调用方依赖原有行为、旧数据能否继续读取。改动涉及多种语言或框架时，它会核对接口两端的实现，使用各组件自己的构建和测试工具。

## 安装

在 Codex 中粘贴这条请求。

```text
用 $skill-installer 安装 https://github.com/Jinghao-coding/codebase-review/tree/main/skills/project-understanding-and-code-review
```

安装后重启 Codex。在技能列表中选择 **Codebase Review**，或输入 `$project-understanding-and-code-review`。

## 试试看

- **读懂功能。**「我点了导出之后，哪里会生成文件？页面怎么知道文件可以下载了？」
- **审查第一版代码。**「这是一个解析库的第一次提交。用户按 README 的示例调用公开接口，能得到示例里的结果吗？」
- **审查跨语言改动。**「Rust 命令行工具生成报告，Python 包负责读取。读取逻辑改了以后，旧报告里编号开头的零还能保留吗？」

技能默认用英文。需要中文解释或评审意见时，可以直接用中文提出要求。[中文评审示例](skills/project-understanding-and-code-review/references/writing-in-chinese.md)

## 评审意见示例

> 后台任务先把导出标为「完成」，再删除临时文件。如果删除失败，下一次重试会跳过已完成的导出，临时文件就会留在磁盘上。可以让清理步骤在导出完成后仍然能重试。

## 评审方法

HERO 默认开启。它会核对新增校验能否处理项目实际会遇到的问题、测试能否发现这些问题，也会检查哪些调用方或具体用例需要新增的分支和封装。本次任务需要跳过 HERO 时，可以输入 `HERO: off`。[HERO Anti-OverDefense](https://github.com/wanshuiyin/HERO-Anti-OverDefense/blob/main/RULES.md)

[评审指南](skills/project-understanding-and-code-review/references/review-guides.md) · [更多示例](skills/project-understanding-and-code-review/references/examples.md) · [Apache-2.0 许可证](LICENSE)
