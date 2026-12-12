---
title: "练习 4 - 监视和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前两节练习中，你让 Copilot 云代理执行了三个任务，以改进用户体验并添加功能。云代理虽然能够异步自主工作，但监视任务仍很重要。

你可以使用多种工具管理分配给云代理的任务，包括 GitHub.com 上的[代理页面][agents-page]。在这个任务控制中心，可以查看所有拥有未关闭拉取请求（PR）的代理任务、检查代理执行的操作，并引导正在进行的会话。

本课将学习如何：

- 使用代理页面监视云代理任务。
- 引导正在进行的会话，请求添加其他功能。

## 场景

团队要求添加高对比度模式后，意识到也可以同时添加浅色模式。由于代理已经在更新网站样式并添加切换功能，因此你希望引导代理同时实现这两种模式。

## 查看 Copilot 云代理任务

1. 打开 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到已分配给 Copilot 的任务，包括更新代码文档、生成用于修改游戏的 API，以及为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 创建 Copilot 的工作环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的各项步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 的工作状态和处理方式而有所不同。

4. 另请查看右侧的 PR 面板，在此处可以查看 PR 和变更文件，以便进一步监视工作。

## 引导云代理

现在让 Copilot 在实现高对比度模式的同时，也添加浅色模式。

1. 选择与添加高对比度模式相关的会话。具体标题取决于 Copilot 使用的名称和当前工作状态。

   ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 监视会话几分钟，直到它显示设置已完成并开始工作。此时会看到类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![代理页面中突出显示的引导活动会话对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 完成工作

和之前一样，Copilot 会继续处理更新后的任务。发送提示时，如果它正在执行某个步骤，会在完成当前步骤后将新要求纳入工作流程。

这需要几分钟，可以趁此机会回顾目前学到的内容。

## 总结和后续步骤

本课介绍了 Copilot 代理页面，这是监视和引导 GitHub Copilot 云代理任务的中心位置。你可以跟踪活动和已完成的任务、审查工作，也可以调整正在进行任务的范围或提供更多指导。

本课中，你：

- 使用任务控制中心和代理页面监视了云代理任务。
- 引导正在进行的会话，请求添加功能。

Copilot 正在完成功能。接下来[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 代理页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
