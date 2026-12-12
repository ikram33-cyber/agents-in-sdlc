---
title: "练习 2 - 使用 Copilot 代理模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是简单的应用更新，通常也需要修改多个文件并执行测试。开发者需要找到所有相关文件、进行修改、运行测试、调试，发现遗漏后再继续更新。Copilot 代理模式可以在 IDE 中更自主地工作：先探索项目结构，再协调修改多个文件、运行测试并修复发现的问题。

这正是 Copilot 代理模式的用武之地。

> [!NOTE]
> 代理模式和云代理名称相似，但适用于不同场景。代理模式在 IDE 中执行任务，便于快速反馈和交互；云代理则异步工作，像团队成员一样通过议题和拉取请求与你协作。

本练习将学习如何：

- 让 Copilot 代理模式探索项目、识别相关文件并协调多处变更。
- 使用 GitHub Copilot 代理模式跨 UI 和数据层实现新功能。
- 在将代码合并到代码库之前，审查 Copilot 代理模式生成的变更和测试。

## 场景

随着游戏列表不断增加，你希望用户能按类别和发行商筛选。上一练习已添加发行商辅助函数，现在将使用 Copilot 代理模式完成其余数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

Tailspin Toys 是一个以开发者为主题的桌游众筹网站。用户可以浏览游戏列表和详情。该网站是单个 Astro 应用，页面通过 Drizzle ORM 在构建时查询本地 SQLite 数据库，没有单独的后端 API 或客户端 UI 框架。可复用的数据访问辅助函数放在 `src/lib/` 中；交互功能由使用标准 DOM API 的精简 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动 Astro 开发服务器。

1. 返回 Codespace；上一练习结束后应位于 `main`。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开终端。
3. 更新 `main` 并创建筛选功能分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 启动网站：

   ```bash
   npm run dev
   ```

   服务器准备就绪后，会显示类似以下内容的横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），再选择终端中的 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 如果 Codespaces 弹出窗口，询问是否打开 `http://localhost:4321`，选择 **x** 将其关闭。选择 Codespace 终端中的 localhost 链接时，会自动转到 `https://<your-codespace-name>-4321.app.github.dev/`，这是指向 Codespace Web 服务器的私有隧道。

### 浏览网站

网站主要功能包括：

- **首页**：显示桌游列表，包括标题、图片和描述。
- **游戏详情页**：选择游戏后会进入详情页，查看标题、描述、发行商和类别等信息。

## 使用 Copilot 探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始干净的新会话。

从模板创建项目时会自动生成议题待办列表。让 GitHub Copilot 查看这些事项。

1. 在 Chat 视图的代理下拉菜单中选择 **Agent**。

   ![Chat 视图中代理选择器的截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并非推荐特定模型。构建本工作坊时使用了 Claude Sonnet 4.5，希望模型输出相对一致。由于大型语言模型具有概率性，你得到的建议可能与示例不同，这是正常现象。

> [!NOTE]
> 由于模型具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 使用以下提示查看待办议题并按用户价值排序：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue** 以运行列出所有议题的命令。
5. 查看生成的议题列表和优先级建议。

Copilot 还会根据它认为对用户最有用的程度为议题排序。

## 查看指令文件

生成代码前，先查看用于向 Copilot 提供上下文的指令文件。项目的 [UI 指令文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)说明了如何为网站添加功能。

1. 打开 `.github/instructions/ui.instructions.md`。
2. 记录文件中的整体指导，包括：
   - 项目架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 指向不同文件类型具体说明的链接，包括：
     - Astro。
     - Tailwind CSS。
     - Drizzle。

> [!TIP]
> 指令文件可以引用其他指令文件和项目文件。路径相对于当前指令文件，可用于复用内容、拆分复杂指导并提供示例。

## 实现筛选功能

完成筛选至少需要对应用做三方面更新：

- 在数据层（`src/lib/`）添加或完善筛选逻辑。
- 添加或更新筛选测试。
- 更新游戏列表页并添加筛选 UI。

合并前还必须运行并通过测试。Copilot 代理模式可以执行这些任务。

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，再选择 `ui` 指令文件。

   ![选择 UI 指令文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图中仍选择 **Agent**。

   ![Chat 视图中代理选择器的截图。](../../../_images/shared-chat-mode-selector.png)

4. 使用以下提示，要求 Copilot 根据待办议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. 观察 Copilot 如何探索项目、定位数据层辅助函数、UI 和测试，修改文件并运行测试。

   ![Copilot 正在探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

6. 按 Copilot 的提示选择 **Continue** 运行测试。过程中可能会短暂停顿或出现测试失败；Copilot 会在代码生成和测试之间迭代，直至任务完成且未发现错误。

   ![Copilot Chat 窗格中询问用户是否允许运行测试的对话框](../../../_images/ex3-agent-mode-run-tests.png)

> [!NOTE]
> Copilot 会探索项目、修改文件并运行测试。任务复杂度和代码库大小会影响所需时间。处理中，代码编辑器可能会显示 **Keep** 和 **Undo** 按钮。Copilot 完成后，每项变更都会显示 **Keep** 或 **Undo**，因此无需在工作进行中选择。

   ![包含 Copilot 代理模式完整会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

7. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 始终审查 Copilot 或其他 AI 工具生成的代码。

8. 返回浏览器中的运行网站，体验新功能。
9. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习中，你了解了如何使用 GitHub Copilot 代理模式为 Tailspin Toys 添加功能。你学习了如何：

- 使用 GitHub Copilot 代理模式跨 UI 和数据层实现新功能。
- 让 Copilot 代理模式探索项目、识别相关文件并协调多处变更。
- 在将代码合并到代码库之前，审查 Copilot 代理模式生成的变更和测试。

接下来使用 [Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 额外练习——实现分页

随着游戏列表增加，需要启用分页。使用本练习所学知识，让 Copilot 更新网站并实现分页。编写提示时可以考虑：

- 遵循现有最佳实践，包括使用已有指令文件。
- 确定分页方式，以及页面大小由用户选择还是固定设置。
- 提供必要指导，让 Copilot 按照你的预期实现功能。
- 与 GitHub Copilot 迭代协作，提出修改要求并提供上下文。这是使用 Copilot 的正常流程。

## 资源

- [Copilot ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的代理模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
