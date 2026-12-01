# 代码审查

[English](README.md)

一个用来读懂陌生代码、审查 PR 的 Codex 技能。它可以从页面、命令行或 API 入口追到执行结果，也可以结合调用方、配置和测试，查清一处改动会影响谁。

## 安装

在 Codex 中粘贴这条请求。

```text
用 $skill-installer 安装 https://github.com/Jinghao-coding/codebase-review/tree/main/skills/project-understanding-and-code-review
```

安装后重启 Codex。在技能列表中选择 **Codebase Review**，或输入 `$project-understanding-and-code-review`。

## 试试看

- **读懂功能。**「我点了导出之后，哪里会生成文件？页面怎么知道文件可以下载了？」
- **审查改动。**「请审一下这个 PR。后端已经写入成功，客户端等响应时超时了。客户端重试会写入两次吗？」

技能默认用英文。需要中文解释或评审意见时，可以直接用中文提出要求。[中文评审示例](skills/project-understanding-and-code-review/references/writing-in-chinese.md)

## 评审意见示例

> 后台任务先把导出标为「完成」，再删除临时文件。如果删除失败，下一次重试会跳过已完成的导出，临时文件就会留在磁盘上。可以让清理步骤在导出完成后仍然能重试。

## 评审方法

HERO 默认开启。它会核对新增校验能否处理项目实际会遇到的问题、测试能否发现这些问题，也会检查新增分支和封装是否有实际用途。本次任务需要跳过 HERO 时，可以输入 `HERO: off`。[HERO Anti-OverDefense](https://github.com/wanshuiyin/HERO-Anti-OverDefense/blob/main/RULES.md)

[评审指南](skills/project-understanding-and-code-review/references/review-guides.md) · [更多示例](skills/project-understanding-and-code-review/references/examples.md) · [Apache-2.0 许可证](LICENSE)
