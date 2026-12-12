---
title: "练习 1 - 自定义指令（云代理）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云代理 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，或 Copilot 需要了解背景信息，就应确保它能够获取这些上下文。[指令文件][instruction-files]用于提供此类指导，帮助 Copilot 理解你想要做什么以及应该如何完成。

本练习将学习如何：

- 通过存储库自定义指令和按路径限定的指令文件，向 Copilot 提供项目上下文、编码指南和文档规范。
- 在 `.github/copilot-instructions.md` 中添加新的全局存储库标准。

> [!NOTE]
> 与 VS Code 和 CLI 工作环境不同，此处不会并排比较更新前后的提示。Copilot 云代理会异步处理 GitHub 议题，因此难以实时展示差异。后续审查云代理生成的 PR 时，可以看到指令文件产生的影响。

## 指令文件

### 场景

Tailspin Toys 有一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用暗色模式并具有现代感。
- 应以 TSDoc 文档注释的形式为代码添加文档。
- 每个文件开头都应添加注释块，说明文件用途。

通过指令文件，可以确保 Copilot 按照这些实践执行任务。

### 自定义指令

自定义指令可向 Copilot 提供上下文和偏好，帮助它了解你的编码风格和要求。你可以指定编码规范、库以及希望添加的注释类型。指令可以适用于整个存储库，也可以针对特定文件或任务。

指令文件有两种：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送此文件，适合存放与大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md`：适合为特定任务或文件类型（例如 TypeScript、Astro、UI 组件或单元测试）提供指南。

> [!NOTE]
> IDE 中的指令文件只用于 Copilot Chat 生成代码，不用于代码补全或下一步编辑建议。Copilot Chat、Copilot CLI 和 Copilot 云代理在生成代码时都会使用存储库级指令和带 `applyTo` frontmatter 的 `*.instructions.md` 文件。Copilot 也支持 AGENTS.md 和 CLAUDE.md 等其他标准的指令文件。

### 管理指令文件的最佳实践

完整讨论如何创建指令文件超出了本工作坊的范围，但示例项目展示了一种有代表性的做法。总体而言：

- 将 `copilot-instructions.md` 用于项目级指导，例如项目说明、结构和全局编码标准。
- 使用 `*.instructions.md` 为文件类型（单元测试、Astro 组件、数据层）或具体任务提供指导。
- 使用自然语言，保持说明清楚，并提供正反示例。

指令文件没有唯一的编写方式。通过试验找出适合项目的做法。

> [!TIP]
> 使用 GitHub Copilot 的项目应维护完善的指令文件。项目中包含[更新 UI][ui-instructions]和 [Astro][astro-instructions]等任务的示例指令。Copilot 也能协助生成指令文件；不同工作环境的入口各不相同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。工作坊会在相关课程中介绍这些功能。
>
> 若要查找模板和起点示例，可以查看包含指令文件、自定义代理和其他资源的 [awesome-copilot][awesome-copilot]。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

## 查看项目中的自定义指令文件

阅读存储库中已有的核心 `copilot-instructions.md` 和各类 `*.instructions.md` 文件。可在编辑器或 GitHub Web 界面中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。**Code standards** 下还有 **GitHub Actions Workflows** 指南。这些内容适用于你与 Copilot 的各种交互。
3. 浏览 `.github/instructions` 文件夹，其中包含 Astro、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。顶部的 `applyTo` 字段设置了相对于存储库根目录的 glob；例如，`**/*.test.ts` 会匹配 TypeScript 测试文件。
5. 查看此文件中针对单元测试的具体指令。
6. 打开 `.github/instructions/drizzle.instructions.md` 并查看末尾。它链接到其他指令文件（如 `unit-tests.instructions.md`）和项目文件。这种方式可以拆分较大的指令集并复用示例；其中路径相对于指令文件，而非存储库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求添加代码文档。接下来将添加 TSDoc 文档注释和文件头注释规则。

## 添加新的存储库标准

本课只需修改一次文件：添加全局规则，要求以 TSDoc 文档注释和文件级注释块记录代码。之后的练习中，云代理处理议题时会遵循此规则。

首先创建分支：

```bash
git checkout -b custom-instructions-cloud
```

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分（大约第 27 行），注意当前尚未规定代码文档要求。
3. 在现有规范下方添加以下 Markdown：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 指令文件既可以放在 `.github/copilot-instructions.md` 中，提供全局指导，也可以放在 `*.instructions.md` 文件中，适用于特定语言、文件类型或任务。仓库级文件适合放置刚刚添加的全局文档规范。

## 提交、推送并合并指令更新

云代理会读取议题目标分支中的指令。下一练习中，Copilot 会从 `main` 分支创建分支，因此必须先将指令更新合并到 `main`。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 合并到 `main` 的拉取请求并完成合并。后续练习中，云代理便能读取这些指令。

> [!TIP]
> 如果希望直接在 `main` 分支上完成此工作坊，可以跳过创建分支，直接提交到 `main`。此处创建分支是为了模拟真实项目的工作方式。

## 总结和后续步骤

你了解了 Copilot 如何读取项目中的指令文件，并在 `.github/copilot-instructions.md` 中添加了全局存储库标准。后续课程中，你会看到云代理创建的拉取请求如何遵循该标准。

接下来，将第一个议题[分配给 Copilot 云代理][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的五个技巧][copilot-instructions-five-tips]
- [Awesome Copilot：指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
