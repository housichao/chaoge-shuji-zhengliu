# 书籍蒸馏 · Book to Skills

把书、讲稿和访谈中的方法提炼成 AI 助手能反复调用的技能。每个技能都要说明适用场景、操作步骤、原文依据，以及什么时候应该停下来。

**Example** · A workshop transcript explains how to review a rough cut. This skill looks for recurring decisions, checks them against the transcript, and turns supported methods into reusable instructions for reviewing the next cut. The workflow and templates are written in Chinese.

## 快速开始

1. 下载并解压本仓库，将包含 `SKILL.md`、`references/` 和 `agents/` 的文件夹命名为 `chaoge-shuji-zhengliu`。
2. 将整个文件夹放进项目的 `.agents/skills/`，在 Codex 中重新打开项目。也可以用支持 Agent Skills 的助手导入整个文件夹。
3. 在可写的工作目录放入你有权处理的材料，按下面的方式提问。文件名可替换。

> 用 $chaoge-shuji-zhengliu 蒸馏《剪辑复盘课.md》，把讲师反复使用的判断方法做成可调用的技能包。

适合有明确方法和案例的长文本。单份或合并后的材料至少需要 5,000 字。同一主题的多份短讲稿可以合并处理。扫描件需先识别文字，PDF 和 Word 的读取能力取决于所使用的助手。

## 一个例子

假设你在两次复盘中都提到，观众看不懂人物为何离开时，先请对方指出角色做决定的瞬间，再检查前一个镜头有没有交代触发这个决定的信息。

如果材料提供了足够证据，生成的技能就可以在你问“观众觉得主角突然走掉很奇怪，帮我看看这段”时，引导你找出决定发生的位置、检查前面的信息，再选择补镜头或调整顺序。若你刻意把动机留到后面揭晓，技能还应提醒你保留悬念。这是用法示意，实际结果取决于原文。

## 如何检查结果

工作目录下会生成 `蒸馏_<标题>/`。先看 `清单.md` 了解哪些方法入选、哪些被淘汰，再看 `技能包/测试题.md` 检查相似任务是否容易叫错技能。按 `怎么用.md` 选择需要的技能导入。中断后，告诉助手“继续蒸馏，目录在……”并附上工作目录路径。

提取过程分别关注框架、原则、案例、反例和术语。支持多智能体的环境可以并行处理，其余环境按顺序处理。工作目录会保存原文分块和摘录，分享前请检查内容和授权。

## English quick start

Copy this repository into `.agents/skills/chaoge-shuji-zhengliu/` in your project and reopen it in Codex. Provide a readable, method-rich document and ask: “Use $chaoge-shuji-zhengliu to turn my workshop transcript into reusable skills.” Review the generated skill folders and trigger questions before installing individual skills. The workflow saves source excerpts locally in the working directory.

## 反馈与许可

欢迎通过 [Issues](https://github.com/housichao/chaoge-shuji-zhengliu/issues) 提交可复现的问题。请附上助手名称、材料类型、触发语和预期结果，示例请使用自编或已获授权的片段。

[MIT License](LICENSE) · Copyright (c) 2026 housichao
