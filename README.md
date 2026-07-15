# 文字与视觉成品评审 Skill

> Review completed text and visual work before delivery.

这是一个通用审稿 Skill，用来检查已经完成的文字和视觉内容，例如文章、报告、PPT、PDF、网页、表格、图表、图片和视频片段。

它只审不改，重点找出会影响理解、可信度、正常阅读或视觉传达的实质问题，并把必须修改的问题和可选优化分开。

## 它检查什么

- **文字表达**：是否专业、自然、简单，是否有空话、套话、重复、AI腔或内部工作语言。
- **数字、事实和证据**：关键事实是否有可靠来源，数字是否有时间、单位、币种和统计口径，事实、计算、推断、情景和未知是否混淆。
- **认知翻译**：陌生数字是否给出必要的绝对量、尺度参照和实际含义。
- **表格与视觉**：表格、图表和页面是否真正帮助理解，还是只把文字换成方格、卡片或装饰。
- **内部一致性**：标题、正文、数字、表格和视觉是否互相支持，前后是否矛盾。
- **审核边界**：结论只覆盖实际读取的内容；没有检查的部分不作判断。

## 可以审什么

既可以审核完整成品，也可以只审核明确指定的一部分，例如：

- 一篇文章或一个章节；
- 一份报告或其中若干页；
- 一页PPT、一张图表或一个网页；
- 一张图片或一段视频内容。

如果只提交局部内容，审核结论也只适用于该范围，不会推断未提供的部分。

## 审核结果

Skill使用三个结论：

- `PASS`：实际覆盖范围内没有确认的实质问题；
- `REVISE`：存在必须修改的实质问题；
- `BLOCKED`：内容无法读取、评审范围不明确，或无法完整覆盖指定范围。

每个必须修改的问题都应说明：

1. 准确位置；
2. 实际问题；
3. 违反的审核规则；
4. 为什么构成实质问题；
5. 什么状态算关闭。

## 支持语言

审核规则使用中文编写，可以评审中文或英文内容。英文审核质量取决于所用模型对英文的理解能力。

能否直接读取PDF、图片或视频，取决于运行环境提供的工具和多模态能力。

## 安装

### Hermes Agent

```bash
git clone \
  https://github.com/someonelxl/review-finished-work.git \
  ~/.hermes/skills/analysis/review-finished-work
```

加载名称：

```text
review-finished-work
```

其他兼容Agent Skills的运行环境，可以把本仓库的`SKILL.md`放入其常规Skill目录。

## 使用示例

审核完整文件：

```text
请使用 review-finished-work 审核这份PDF，只审不改。
```

审核指定部分：

```text
请使用 review-finished-work 审核这份报告的第3—8页。
重点检查文字表达、数字证据、表格和内部一致性，只审不改。
```

审核一段文字：

```text
请使用 review-finished-work 审核下面这段文字。
请区分必须修改的问题和可选优化。
```

## 仓库文件

- `SKILL.md`：完整审核规则；
- `LICENSE`：MIT License。

## English Summary

This is a practical review skill for completed text and visual work, including articles, reports, presentations, PDFs, web pages, tables, charts, images, and selected video segments.

It reviews without rewriting. It checks writing quality, facts and evidence, numerical context, tables, visuals, and internal consistency. The review separates problems that materially affect understanding or use from optional improvements.

The rules are written in Chinese and can be applied to Chinese or English content. Review quality depends on the language and multimodal capabilities of the model and runtime.

## Acknowledgment

The development approach was informed by the compact, behavior-focused skill-design principles described by [Microsoft SkillOpt](https://github.com/microsoft/SkillOpt). This repository does not include or depend on SkillOpt code.

## License

MIT
