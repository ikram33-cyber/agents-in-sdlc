---
title: "练习 5 - 监视和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义代理][previous-lesson] |
|:--|

Copilot 代理模式会自主探索代码库、提出变更、编辑文件并运行命令。由于 Copilot Chat 在 VS Code 中实时执行这些工作，你可以查看每次工具调用和文件编辑、以内联方式审查差异、接受或拒绝单项变更，并通过后续提示引导对话。

本练习将学习如何：

- 实时监视无障碍代理的工作。
- 审查并接受建议的文件编辑。
- 在会话进行中引导代理，在高对比度模式之外添加浅色模式切换。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义代理正在实现高对比度模式。工作期间，设计团队又提出请求：为觉得默认主题太暗的用户添加浅色模式。你将引导现有会话扩展工作，而不是从头开始新对话。

## 监视 Copilot 的进度

Copilot Chat 视图会显示代理执行的每个步骤，包括读取文件、运行命令和提出编辑。每项文件编辑都以内联差异和 **Keep** / **Undo** 控件显示。

1. 返回练习 4 中使用的 Copilot Chat 视图。
2. 随着代理工作，滚动聊天内容查看工具调用、文件读取、编辑和请求运行的终端命令。
3. 对于代理提出的编辑：
   - 选择 **Keep** 接受变更。
   - 选择 **Undo** 撤销变更，让代理再尝试一次。
4. 也可以选择聊天顶部的 **Files changed** 指示器，查看本次会话中代理修改的全部文件。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），代理会暂停并显示 **Allow** 提示。只批准你认可的命令。

5. 等待代理完成高对比度模式，并查看其最终变更摘要。

## 引导代理添加浅色模式

高对比度模式完成后，在同一对话中添加浅色模式切换。由于继续使用相同会话，代理会保留先前工作的上下文，包括修改的组件、样式方案和本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. 代理会检查已有变更并提出浅色模式的修改。
3. 像审查高对比度模式一样，使用 **Keep** 或 **Undo** 审查每项编辑。
4. 如果代理的方向不符合预期（例如尝试重构切换 UI），可以选择输入框旁的 **Stop** 按钮停止任务，然后发送澄清提示。

> [!TIP]
> 引导正在进行的会话比重新开始更快。可以用后续提示调整方向，例如要求简化 CSS、将浅色模式加入现有设置面板，或为两个切换项添加键盘快捷键。

## 审查工作集

提交工作前，检查代理修改的全部内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 审查变更文件列表，其中应包含 Astro 组件、样式和相关测试。
3. 打开部分文件查看差异，确认无障碍代理采用了 ARIA 属性、键盘导航、语义化 HTML，并使用本地存储保留设置。
4. 满意后，在 Source Control 面板中暂存并提交变更。下一课会发布这些变更。

## 总结和后续步骤

你使用 Copilot Chat 代理模式监视并引导正在进行的会话，逐项审查文件编辑、接受或拒绝变更，并在保留上下文的情况下发送后续提示扩展任务。

本课中，你了解了如何实时监视代理、接受或拒绝单项文件编辑，以及在会话进行中通过后续提示引导工作。

接下来，在[发布无障碍功能拉取请求并审查本地自定义代理的成果][next-lesson]。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
