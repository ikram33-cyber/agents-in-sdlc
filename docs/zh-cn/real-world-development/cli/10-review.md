---
title: "第 10 课 - 回顾与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用自定义项和后续资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你使用 GitHub Copilot CLI 完成了 Tailspin Toys 的连续开发工作流。你：

- 准备了 Codespace、安装 Copilot CLI、探索项目，并找到预置的筛选议题。
- 添加星级评分，在转发的浏览器中检查结果，并手动合并了首个拉取请求（PR）。
- 从筛选议题开始，在 Plan 模式下确定方案，在 Autopilot 模式下实现，并在 Interactive 模式下审查结果。
- 使用自定义指令指导代理，然后自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol (MCP) 服务器，并在真实浏览器中体验筛选功能。
- 创建并选择质量保证（QA）自定义代理，根据要求、覆盖率、技能结果和浏览器证据进行评估。
- 审查完整的筛选变更，并授权 Agent Merge 处理筛选 PR。
- 探索用于上下文、模型、共享和可选云端委派的斜杠命令。

## 你交付的内容

本工作坊有两个 PR 里程碑，每个里程碑都从更新后的 `main` 分支创建独立分支：

1. **星级评分**：在游戏卡片上显示现有的 `starRating`，并明确标注未评分状态。
2. **筛选和质量工作流**：实现筛选、更新指令并将其应用于功能、自定义 `quality-checks` 报告、创建 QA 配置，并添加相关测试。

从规划筛选功能到创建 PR，你始终使用同一段对话和同一分支。为了简化工作坊，我们把这些工作放在一个 PR 中。

## 不同类型的验证

你通过自动化测试、亲自检查浏览器，以及使用 Copilot 通过 MCP 探索浏览器，检查了代码。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA 代理在创建 PR 前综合这些结果，并审查要求和测试覆盖率。

添加的测试应弥补实际缺口；QA 运行后不需要新增测试也可能是正确结果。授权合并前，请审查代码和证据；变更后应更新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本工作坊中，你更新了指令、自定义了技能、创建了 QA 配置并设置了 MCP 服务器。可以在多个对话中复用这些自定义项，并根据团队需求调整。指令设定标准，技能描述可重复执行的任务，自定义代理定义专门角色，MCP 服务器连接外部工具。请审查实际变更和工具结果，而不只是代理总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 先考虑方案，使用 **Interactive** 跟进聚焦的变更，使用 **Autopilot** 处理范围明确的任务。常规编辑可选择更快的模型；复杂工作则选择能力更强的模型。

上下文与基础设施同样重要。清晰说明要构建**什么**、**为什么**以及**如何**构建，会显著影响输出。

## 更多探索

你已掌握核心工作流，还可以了解一些 CLI 功能：

- `/review`：让代码审查代理分析变更。
- `/rubber-duck`：讨论问题并获得另一种观点。
- `/fleet`：并行协调彼此独立的子任务。
- `/worktree`：隔离一项单独任务。
- `/delegate`：将任务发送给 Copilot 云代理。

## 后续步骤

提升工具使用能力的最佳方法就是继续使用它！可以用它处理生产代码、个人项目，或者你多年来一直想做却尚未动手的小应用。与团队分享经验，也向团队成员学习。别忘了继续探索文档。

如果想从终端扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若想比较其他环境，可以探索 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot 云代理工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
