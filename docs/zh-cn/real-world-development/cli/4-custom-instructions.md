---
title: "第 4 课 - 使用自定义指令指导 Copilot"
description: "了解存储库指令，添加文档规范，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，应让 Copilot 能够访问相关指导。[指令文件][instruction-files]不仅说明你想要什么代码，也说明代码应如何组织。构建完筛选功能后，你将了解 Copilot 使用的指令、添加文档规范，并将其应用于代码。

本课将学习如何：

- 了解存储库指令和按路径限定的指令文件如何传递给代理。
- 更新指令文件，确保遵循编码标准。
- 了解指令文件如何影响代码。

## 场景

Tailspin Toys 有一套开发实践指南和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值（如有可注入的 `db` 参数，也要说明）。
- 可复用 Astro 组件应说明其 `Props` 接口；相关代码变更时，注释也应保持更新。
- 应保留现有格式和 lint 指南。

通过使用指令文件，你可以确保 Copilot 按照这些实践执行任务。

## 指令文件

自定义指令可向 Copilot 提供上下文和偏好，帮助它理解你的编码风格和要求。你可以指定编码规范、库以及希望包含的注释类型。指令既可以适用于整个存储库，也可以针对特定文件或任务。

指令文件有两种：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会发送此文件。它应包含大多数请求都适用的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导。

> [!NOTE]
> 不同环境支持的其他指令格式可能不同。使用特定格式前，请查看[自定义指令支持参考][custom-instructions-support]。

## 查看项目中的自定义指令文件

入门项目已包含一组指令文件。先查看已有内容，再进行修改，以了解变更的影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 查看项目简介和编码指导。此文件适用于该存储库中的每次 Copilot 交互。
4. 打开 `.github/instructions` 文件夹，查看其中的 Astro、Drizzle 数据层、测试等指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它设置了决定适用文件范围的 glob。
6. 查看 `.github/instructions/drizzle.instructions.md` 中指向其他指令文件和项目文件的链接。通过这种方式，可以将较大的指令集拆分成可复用的小文件，并为 Copilot 提供参考示例。

## 更新指令以符合团队指南

现有文件是不错的起点，但还缺少一项要求。修改核心 `copilot-instructions.md`，确保新生成的 TypeScript 添加 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，大约位于第 35 行。
2. 在该部分末尾添加以下项目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在对话启动时加载存储库指令。保存更新后的指令后，退出并恢复筛选对话，让 Copilot 在保留功能上下文的同时加载新指导。

1. 如果筛选对话仍处于打开状态，输入 `/exit` 关闭它。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支上恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 让 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并查看变更的 TypeScript 文件。留意新增的 TSDoc 注释，并确认它们准确说明代码。

## 总结和后续步骤

你了解了 Copilot CLI 如何从指令文件获取上下文，并为功能应用了新标准。具体来说，你：

- 了解存储库指令和按路径限定的指令文件如何传递给代理。
- 更新指令文件以确保遵循编码标准。
- 观察指令文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot：指令文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
