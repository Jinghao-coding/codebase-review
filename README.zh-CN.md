# 项目理解与代码审查

[English](README.md)

这个 Codex skill 用来读懂陌生项目、追踪功能是怎么跑的，以及审查代码改动。它会主动查调用方、接口、配置和测试，再用项目里的术语讲清问题。

## 安装

在 Codex 中发出这条请求。

> 用 $skill-installer 安装 https://github.com/Jinghao-coding/project-understanding-and-code-review/tree/main/skills/project-understanding-and-code-review

也可以把[技能目录](skills/project-understanding-and-code-review)复制到本机配置的 skills 目录。`SKILL.md` 和 `references` 放在一起。

## 使用

- `$project-understanding-and-code-review 用一个具体例子讲清楚这个功能，从入口一直讲到结果。`
- `$project-understanding-and-code-review 审一下这个改动，查清失败后用户会看到什么。`
- `$project-understanding-and-code-review 用中文写这几条行内评论，先给我审阅。`

评审会区分本次改动引入的问题、原有问题和还需确认的条件。HERO 在技术评审中默认开启，用来判断校验、兼容分支和测试是否解决了实际问题。用 `HERO: off` 暂停当轮的 HERO 检查，用 `HERO: on` 恢复。

技能正文以英文为主。[中文评审写法](skills/project-understanding-and-code-review/references/writing-in-chinese.md)包含中文句式、术语和示例。

## 评论示例

> 后端已经保存了订阅，客户端等待响应时超时了。客户端重试同一个请求时，后端会再创建一条订阅吗？

## 许可证

采用 [Apache License 2.0](LICENSE)。HERO 部分参考了 [HERO Anti-OverDefense](https://github.com/wanshuiyin/HERO-Anti-OverDefense/blob/main/RULES.md) 的规则。
