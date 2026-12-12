---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：代理模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，或 Copilot 需要了解背景信息，就应确保它能够获取相关上下文。[指令文件][instruction-files]是提供代码生成指导的主要方式。

本练习将学习如何：

- 通过存储库自定义指令和按路径限定的指令文件，向 Copilot 提供项目上下文、编码指南和文档规范。
- 在现有指令下生成筛选功能的第一个数据切片（发行商辅助函数）。
- 在 `.github/copilot-instructions.md` 中添加新的全局存储库标准。
- 再次发送相同提示，观察生成代码如何遵循新标准。
- 将指令更新和筛选功能提交到 `main`，供下一练习使用。

> [!CAUTION]
> 生成的代码可能不完全遵循你设置的标准，因为 Copilot 具有不确定性。本练习旨在观察更新指令前后行为的变化趋势，而不是要求输出逐字相同。

## 指令文件

### 场景

Tailspin Toys 有一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用暗色模式并具有现代感。
- 应以 TSDoc 文档注释的形式为代码添加文档。
- 每个文件开头都应添加说明文件用途的注释块。

通过指令文件，可以确保 Copilot 按照这些实践执行任务。

### 自定义指令

自定义指令可向 Copilot 提供上下文和偏好，帮助它了解你的编码风格和要求。你可以指定编码规范、库以及希望添加的注释类型。指令可以适用于整个存储库，也可以针对特定文件或任务。

指令文件有两种：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送此文件，适合存放项目级信息，如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：为特定任务或文件类型（例如 TypeScript、Astro、UI 组件或单元测试）提供指南。

> [!NOTE]
> IDE 中的指令文件只用于 Copilot Chat 生成代码，不用于代码补全或下一步编辑建议。Copilot Chat、Copilot CLI 和 Copilot 云代理在生成代码时都会使用存储库级指令和带 `applyTo` frontmatter 的 `*.instructions.md` 文件。Copilot 也支持 AGENTS.md 和 CLAUDE.md 等其他标准的指令文件。

### 管理指令文件的最佳实践

- 将 `copilot-instructions.md` 用于项目级指导，例如项目说明、结构和全局编码标准。
- 使用 `*.instructions.md` 为文件类型（单元测试、Astro 组件、数据层）或具体任务提供指导。
- 使用自然语言，保持说明清楚，并提供正反示例。

指令文件没有唯一的编写方式。通过试验找出适合项目的做法。

> [!TIP]
> 项目中包含 UI 更新和 [Astro][astro-instructions]等任务的示例指令。Copilot 也能协助生成指令文件；不同工作环境的入口各不相同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。若想查找模板和起点示例，可以查看包含指令文件、自定义代理和其他资源的 [awesome-copilot][awesome-copilot]。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

## 查看项目中的自定义指令文件

阅读存储库中已有的核心 `copilot-instructions.md` 和各类 `*.instructions.md` 文件。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。**Code standards** 下还有 **GitHub Actions Workflows** 指南。
3. 浏览 `.github/instructions` 文件夹，其中包含 Astro、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。顶部的 `applyTo` 字段设置了相对于存储库根目录的 glob；例如，`**/*.test.ts` 会匹配 TypeScript 测试文件。
5. 查看此文件中针对单元测试的具体指令。
6. 打开 `.github/instructions/drizzle.instructions.md` 并查看末尾。它链接到其他指令文件（如 `unit-tests.instructions.md`）和项目文件。路径相对于指令文件，而非存储库根目录。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求添加代码文档。接下来将添加 TSDoc 文档注释和文件头注释规则。

## 为变更创建分支

按照最佳实践为变更创建分支。

1. 返回之前使用的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始干净的新会话。模式和模型会因练习而异；每一步都会在需要时说明。

先在现有指令下发送提示，之后更新指令并再次发送相同提示，以观察差异。

1. 关闭之前练习遗留的编辑器选项卡，避免 Copilot 获取无关上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应放在哪里。
3. 在 Chat 视图的代理下拉菜单中选择 **Agent**，以便 Copilot 修改文件。

   ![Chat 视图中代理选择器的截图。](../../../_images/shared-chat-mode-selector.png)
4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码变更，通常会同时更新辅助函数及其测试。
6. 注意生成的辅助函数是类型化函数，以 `db` 客户端为首个参数，并返回类型化发行商数组。这来自适用于 `src/lib/*.ts` 的 `.github/instructions/drizzle.instructions.md`。
7. 注意生成的代码**缺少** TSDoc 文档注释和文件级注释块。

> [!CAUTION]
> Copilot 具有概率性，有时即使未要求也会添加文档注释。这并不影响练习：重点是观察添加指令后的一致性改进。

## 添加新的存储库标准

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分（大约第 27 行），注意其中尚无代码文档规则。
3. 在现有规范下方添加以下 Markdown：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存文件。

> [!TIP]
> 存储库级 `.github/copilot-instructions.md` 适合放置全局标准；`*.instructions.md` 文件则适用于特定语言、文件类型或任务。

## 再次发送提示并观察变化

1. 返回 Copilot Chat，选择 **New Chat** 清除上下文。
2. 重新选择 `src/lib/publishers.ts`。
3. 再次发送之前的相同提示。
4. 查看文件顶部是否出现类似以下注释块：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 查看函数是否包含类似以下 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

现在你已指导 Copilot 遵循新的项目标准，并将其应用于后续练习会用到的实际代码。

## 提交并推送指令

指令文件与其他项目资产一样，通过源代码管理进行维护。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开终端。
2. 运行 `git status`，确认指令和辅助函数变更已存在。
3. 暂存并提交指令更新及 Copilot 为辅助函数基础所做的所有变更：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示还有其他支持性变更（例如测试），也要将这些文件加入暂存区。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 推送分支：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，创建拉取请求，并关联待办列表中的文档标准议题。Copilot 可以使用已连接到项目的 GitHub 工具查找议题、创建关联 PR 并合并。

> [!NOTE]
> 这是首次让 Copilot 代表你在 GitHub 上操作。项目模板已配置 GitHub 工具，因此无需额外设置。Copilot 首次使用时，VS Code 可能会提示你登录 GitHub。

1. 在 Codespace 中打开 Copilot Chat，按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Chat 视图，并确认已选择 **Agent**。
2. 使用以下提示，让 Copilot 查找议题并从当前分支创建 PR：

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

3. 按提示选择 **Allow**，允许 Copilot 执行 GitHub 操作。
4. PR 创建后，要求 Copilot 合并 PR 并切回 `main`：

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

5. 检查请求的 GitHub 操作和 shell 命令，并按需选择 **Allow**。

你已借助 GitHub Copilot 创建并合并了拉取请求。

## 总结和后续步骤

你了解了 Copilot 如何读取项目指令，并在 VS Code Copilot Chat 中：

- 发送代码生成提示，观察现有指令下生成的结果。
- 在 `.github/copilot-instructions.md` 中添加新的全局存储库标准。
- 再次发送相同提示，观察生成代码如何遵循新标准。
- 将指令更新和辅助函数基础提交到 `main`，供下一练习使用。

接下来，在[代理模式][next-lesson]中运用这些指令，让 Copilot 跨代码库添加新功能。

## 资源

- [用于自定义 GitHub Copilot 的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的五个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义指令][personal-instructions]
- [Awesome Copilot：指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
