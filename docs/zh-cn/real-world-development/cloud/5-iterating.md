---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理代理][previous-lesson] |
|:--|

## 审查工作

本实验中，你与 GitHub Copilot 一起完成了多项用户体验改进和功能开发任务：为代码添加文档、实现相关游戏功能，以及添加高对比度和浅色模式。现在审查代码变更，必要时向 Copilot 提供反馈以改进结果。

### 场景

使用生成式 AI 并不会改变软件设计和 DevOps 的基本原则。始终需要审查生成的代码，并遵循正常的 DevOps 流程。现在先审查 Copilot 生成的文档、相关游戏功能和无障碍功能，再开放给团队其他成员审查。

## 安全和 GitHub Copilot 云代理

Copilot 云代理会异步且无人监督地执行任务，因此设有安全约束：

- Copilot 对存储库只有读取权限，只能写入它用于处理任务的分支。
- 云代理在 GitHub Actions 中运行，并创建独立、临时的工作环境。
- 运行任何 GitHub Actions 工作流前，都需要人工批准。
- 默认情况下，[外部资源访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先查看 Copilot 云代理生成的第一个 PR，即为代码添加文档的 PR。使用 GitHub.com 的常规 PR 界面。

> [!NOTE]
> PR 中可能显示 GitHub Copilot 被防火墙阻止的警告。这是预期行为，因为默认情况下 Copilot 对外部资源（包括外部 MCP 服务器）的访问受到限制。你可以选择[自定义或禁用 Copilot 云代理防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests** 选项卡，打开 PR 列表。
3. 打开标题类似 **Add missing documentation** 或更具体的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会带有 **[WIP]** 标记。请等待 Copilot 完成；可能需要几分钟，可以趁此休息或回顾已学内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查变更。

   ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新增的 TSDoc 文档注释和其他文档。具体变更可能不同。检查 TSDoc 注释、TypeScript 规范和文件头注释；这些要求来自练习 2 中查看的自定义指令。
6. 审查完成后，返回 **Conversation** 选项卡并向下滚动。
7. 如果看到有工作流等待批准，选择 **Approve and run workflows**。

   ![等待批准的工作流卡片中用于批准并运行工作流的按钮](../../../_images/shared-approve-workflows.png)

8. 工作流会出现在 PR 的检查列表中。正常情况下，单个 Astro 应用的项目检查都应通过。此过程可能需要几分钟。

## 请求 GitHub Copilot 修改

你可以像在团队 PR 中评论一样，在 PR 或代码行内评论中提及 Copilot。Copilot 会读取评论并启动新会话处理反馈。由于生成结果具有不确定性，无法规定唯一的提示；可以要求 Copilot：

- 为每个代码文件顶部添加简要说明文件用途的注释。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用的结构。

1. 添加评论并提及 **@copilot**，请求调整生成的文档。可使用上述建议或提出其他代码文档要求。
2. 选择 **View Session**，查看 Copilot 如何启动新会话并执行更新。
3. 选择 **Back to pull request** 返回 PR。

   ![Copilot 会话页面中用于返回拉取请求的按钮](../../../_images/ex7-back-to-pr.png)
4. Copilot 完成后，PR 中会出现新提交。
5. 选择 **Files changed** 选项卡审查变更。

你可以继续迭代，直到满意为止。之后可以将 PR 从草稿状态改为可审查状态，再合并到主分支。

![将 PR 转为可审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在查看 Copilot 为“在游戏详情页显示相关游戏”议题创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 打开标题类似 **Show related games on the game details page** 或更具体的 PR。
4. 选择 **Files changed** 选项卡，审查 Copilot 生成的代码。
5. 审查完成后，返回 **Conversation** 选项卡并向下滚动。
6. 如果看到有工作流等待批准，选择 **Approve and run workflows**。

   ![等待批准的工作流卡片中用于批准并运行工作流的按钮](../../../_images/shared-approve-workflows.png)

7. 工作流会出现在 PR 的检查列表中。正常情况下，单个 Astro 应用的项目检查都应通过。此过程可能需要几分钟。
8. **可选：**在 Codespace 中切换到此分支，手动测试相关游戏功能。前往 Codespace，打开终端，并将 `<branch-name>` 替换为 Copilot 创建的分支名称（例如 **copilot/fix-8**）：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot 已构建相关游戏功能。你可以继续通过在 **Conversation** 选项卡中评论来请求修改，例如调整显示数量，或补充文件头注释和 TSDoc 文档注释。注意：此议题是在更新自定义指令之前分配的。

## 审查无障碍功能

最后，审查使用无障碍自定义代理实现的功能。PR 应同时包含练习 3 中要求的高对比度模式，以及练习 4 中在任务控制中心提出的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 打开标题类似 **Add high contrast mode to website** 或更具体的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题会带有 **[WIP]** 标记。请等待 Copilot 完成；可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码，重点查看：
   - 用于切换模式的 UI 组件。
   - 使用本地存储保留用户偏好。
   - 高对比度和浅色模式的 CSS 或样式变更。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。
5. 确认所有内容符合预期后，返回 **Conversation** 选项卡并向下滚动。
6. 如果看到有工作流等待批准，选择 **Approve and run workflows**。

   ![等待批准的工作流卡片中用于批准并运行工作流的按钮](../../../_images/shared-approve-workflows.png)

7. 工作流会出现在 PR 检查列表中。正常情况下，单个 Astro 应用的项目检查都应通过。此过程可能需要几分钟。
8. **可选：**在 Codespace 中切换到 Copilot 创建的分支，手动测试无障碍功能：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   然后启动应用，在浏览器中测试高对比度和浅色模式切换，确认它们按预期工作并在页面重新加载后保留设置。

无障碍自定义代理帮助 Copilot 按照无障碍最佳实践实现功能。如果发现问题，可以像处理之前的 PR 一样，在评论中提及 **@copilot** 并请求更新。

## 可选练习——继续委派任务

云代理适合处理待办事项，让你专注于其他工作。可以在自己的存储库中再创建几个议题并分配给 Copilot，例如：

- 在游戏详情页创建支持者兴趣表单。
- 为游戏列表页添加分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云代理工作环境。通过这些课程，你：

- 检查了存储库自带的自定义指令，了解其对云代理输出的影响。
- 将议题分配给 Copilot 云代理，并观察它异步设置环境、制定计划和执行任务。
- 创建并使用无障碍自定义代理，添加高对比度和浅色模式切换功能。
- 使用 Copilot 代理页面监视并引导无障碍会话。
- 审查并迭代改进云代理的拉取请求，通过提及 `@copilot` 请求修改并批准工作流。

## 回顾和后续步骤

云代理工作环境已完成。其他工作环境可以帮助你继续练习：

- 🖥️ **[VS Code 工作环境](../../vscode/)**：在 IDE 中探索 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 工作环境](../../cli/)**：在终端中交付两个经过审查的变更，体验 Plan 和 Autopilot 模式、代理技能、自定义 QA 代理、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云代理桥接。

你也可以在自己的存储库中尝试以下后续任务：

- 将重构或测试覆盖率议题分配给云代理。
- 为其他领域创建自定义代理。
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 代理][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云代理防火墙][agent-firewall]

---

| [← 上一课：管理代理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
