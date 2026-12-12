---
title: "练习 2 - GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

许多组织都面临技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云代理能够自主更新代码和添加功能。完成任务后，它会创建待审查的草稿 PR，让人工开发者进行检查，从而把繁琐任务交给代理，并让开发者专注于更重要的工作。

本课将使用 Copilot 云代理探索以下内容：

- 自定义代码生成环境。
- 确保操作以安全的方式执行。
- 明确限定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初开发网站的承包商没有为项目编写文档。团队希望先为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改进游戏发现功能：在每款游戏的详情页上显示同类别的相关游戏，供用户继续浏览。当前不需要完善的最终实现，只要能支持用户体验验收测试即可。这项工作目前受阻，优先级低于其他议题。

这类任务很容易被不断推迟，适合交给 Copilot 云代理异步处理。开发者可继续处理其他工作，稍后再回来审查代理的成果。

## 介绍 GitHub Copilot 云代理

[GitHub Copilot 云代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像人工开发者一样在后台执行任务。你可以[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求跟踪进度、设置工作环境并开始处理任务。你可以在会话进行中或完成后查看它的工作。方案准备好供审查时，它会在 PR 中标记你。

## 明确限定指令范围的重要性

GitHub Copilot 没有魔法，不能代替思考。即使看似简单的操作，也可能包含复杂细节，因此要谨慎限定[云代理任务的范围][cloud-agent-best-practices]。把它当作 AI 结对程序员：分阶段工作、学习、试验并逐步调整。生成式 AI 不会改变软件开发的基本原则。

## 此存储库中的自定义指令

之前的练习介绍了自定义指令及其对 Copilot 的指导作用。若已完成自定义指令练习，就已看到 `.github/copilot-instructions.md` 的作用；否则可以先快速查看。分配任务前，以只读方式检查存储库中的指令文件，稍后便能观察它们的影响：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 规范和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它将指令限定到 `**/*.test.ts` 文件。

在下一节中，将 `Code lacks documentation` 议题分配给云代理。审查生成的 PR 时，留意 TSDoc 文档注释、TypeScript 规范和文件头注释；这些内容来自上述指令文件。

## 设置云代理开发环境

云代理通过 [GitHub Actions][github-actions] 执行工作。你可以在 `.github/workflows/copilot-setup-steps.yml` 中创建[专用设置工作流][setup-workflow]，在代理开始工作前安装所需工具和依赖项。本实验已预先配置此工作流，为云代理提供 Node.js、项目依赖、端到端测试所需浏览器，以及已迁移和填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为这些步骤配置所需的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果设置步骤需要克隆存储库（例如安装依赖项），就需要 `contents: read` 权限。如果设置步骤不克隆存储库，步骤完成后 Copilot 会自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，为构建和测试准备数据。
      - name: Set up the database
        run: npm run db:setup
```

此工作流与其他 GitHub 工作流类似，但有几点需要注意：

- 它包含一个名为 `copilot-setup-steps` 的作业，会在 Copilot 开始处理 PR 前于 GitHub Actions 中运行。
- `workflow_dispatch` 触发器可让你从存储库的 **Actions** 选项卡手动运行工作流，以验证它能否成功运行，而不必等待 Copilot 启动它。

## 添加文档

虽然大家都理解文档的重要性，但大多数项目中的信息都已过时或缺少文档。这类技术债务常常无人处理，会降低效率、增加维护难度，也让新开发者更难加入团队。Copilot 擅长创建文档，因此非常适合将这类议题分配给 Copilot 云代理。代理会在后台生成所需文档，你可以在后续练习中审查成果。

1. 在新的浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建新议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

   ![Copilot 议题分配详细信息](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests** 选项卡。
11. 打开新建的拉取请求（PR），标题类似 `[WIP]: Code lacks documentation`。如果列表中暂未显示新 PR，请稍等一两分钟并刷新浏览器。
12. 几分钟后，Copilot 应会创建待办列表。

> [!NOTE]
> Copilot 可能需要几分钟才会在 PR 中显示待办列表。它正在创建环境（运行前文介绍的工作流）、分析项目并确定最佳处理方案。

13. 检查待办列表及代理计划完成的任务。
14. 向下滚动 PR 时间线，查看 Copilot 已开始处理议题的更新。
15. 选择 **View session**。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新页面才能看到更新的状态。

16. 查看实时会话，了解 Copilot 如何探索代码并理解当前状态，如何暂停分析并确定合适的计划，以及如何创建代码。

这可能需要几分钟。Copilot 云代理的主要目标之一是异步执行任务，让我们能专注于其他工作。接下来利用这一特点，再为云代理分配一项任务，然后转而编写应用的新功能。

## 为游戏详情页添加相关游戏

正如前面所说，GitHub Copilot 云代理的一大优势是可以拆分工作：你专注于一组任务时，它可以处理另一组。为设计团队添加相关游戏功能可能不会花很长时间，但这段时间仍可用于其他任务。现在将此工作分配给 Copilot 云代理。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，议题的第一条评论中会出现 👀，表示 Copilot 已开始处理任务。

![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理第二项请求！Copilot 云代理的工作方式类似软件工程师，因此无需持续监视；任务完成后再审查即可。现在开始了解如何创建和使用自定义代理。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云代理][copilot-agents]。你可以将议题分配给 Copilot，让它异步处理技术债务、创建新功能，或协助将代码迁移到其他框架。

本课还介绍了如何自定义代码生成环境、确保操作安全、清晰限定议题范围并将议题分配给 Copilot。

云代理在后台工作时，可以继续学习如何[创建和使用自定义代理][next-lesson]。[Copilot 云代理也能使用 MCP 服务器][cloud-agent-mcp]，并可使用之前课程介绍的自定义指令。

## 资源

- [关于 Copilot 云代理][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
