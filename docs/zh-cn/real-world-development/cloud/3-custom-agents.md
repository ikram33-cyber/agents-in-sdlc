---
title: "练习 3 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

[GitHub Copilot 中的自定义代理][custom-agents-concept]是针对开发工作流中特定任务或领域定制的 AI 助手。通过在存储库的 `.github/agents` 文件夹中创建 Markdown 文件，可以为 Copilot 提供专门的指令、最佳实践、编码模式和领域知识，帮助它更有效地完成特定工作。团队可以将专业知识整理成可复用代理，例如检查 [WCAG][wcag] 合规性的无障碍代理、遵循安全编码实践的安全代理，或保持测试模式一致的测试代理。

自定义代理通过项目 `.github/agents` 文件夹中的 Markdown 文件定义，也可以全局定义在 `~/.copilot/agents` 中。每个文件都包含 YAML frontmatter（至少有 `name` 和 `description`），后面跟着描述代理行为、专业知识和指令的 Markdown 提示。

### 自定义代理与代理技能

自定义代理和[代理技能][agent-skills-concept]都主要通过 Markdown 文件定义，并告诉 AI 如何执行操作。简单来说：**自定义代理是工作者，技能是工具**。

自定义代理有独立的上下文窗口，并可协调技能甚至其他代理完成工作。本实验中的无障碍自定义代理会根据无障碍指南审查并更新网站；它可以调用 PR 工作流技能或用于运行和管理测试的技能。

> [!NOTE]
> 编写自定义代理没有唯一的正确方式。与其他 AI 用法一样，应在自己的环境和场景中测试并迭代改进。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

本课将学习如何：

- 了解自定义代理的定义方式。
- 将任务分配给自定义代理。

## 场景

Tailspin Toys 致力于让所有用户都能使用其众筹平台，无论用户的视觉能力或偏好如何。近期反馈显示，一些用户认为当前暗色主题难以阅读，因为文本和背景的对比度不足。设计团队因此要求添加可切换的高对比度模式。

无障碍至关重要，因此你将使用自定义代理尽快生成此功能。

## 查看无障碍自定义代理

项目已为无障碍工作创建自定义代理。返回 Codespace，查看 `.github/agents/accessibility.md`：

1. 留意包含 `name` 和 `description` 字段的 YAML frontmatter。
2. 浏览其核心职责、无障碍最佳实践、HTML/CSS/JavaScript 示例，以及常见问题。

> [!CAUTION]
> 自定义代理必须包含 `name` 和 `description` frontmatter。

## 创建并分配议题

任务控制中心可用于将工作分配给 Copilot 云代理、监视任务、引导会话并提供更多指导。现在创建高对比度模式议题并分配给 Copilot。

1. 打开存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建新议题。
5. 将 **Title** 设置为 `Add high contrast mode to website`。
6. 将 **Description** 设置为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。
9. 从自定义代理列表中选择 **Accessibility agent**。

   ![Copilot 任务分配界面中突出显示自定义代理和无障碍代理](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 会在后台开始处理任务。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 中的自定义代理][custom-agents]，以及如何通过专门的 AI 助手将团队经验和标准整理成可复用指导。本课中，你：

- 了解了自定义代理的定义方式。
- 将任务分配给了自定义代理。

Copilot 正在实现高对比度模式。接下来，在任务控制中心[监视并引导代理会话][next-lesson]。

## 资源

- [关于自定义代理][custom-agents]
- [组织使用自定义代理的准备工作][org-custom-agents]
- [企业使用自定义代理的准备工作][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云代理][previous-lesson] | [下一课：监视和管理代理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
