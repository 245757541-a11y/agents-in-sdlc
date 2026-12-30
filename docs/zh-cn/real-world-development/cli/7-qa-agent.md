---
title: "第 7 课：创建并使用 QA 智能体"
description: "创建 QA 自定义智能体，结合议题要求、quality-checks 技能和 Playwright MCP。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中观察筛选体验。现在将这些能力整合到自定义智能体中，建立清晰且可重复使用的 QA 流程。

本课将学习如何：

- 了解自定义智能体如何结合指令、技能和 MCP 工具。
- 创建并检查可重复使用的质量保证配置。
- 选择 QA 智能体，并根据筛选议题审查它的发现。

## 场景

Tailspin Toys 希望在创建拉取请求（PR）前，一致地审查需求、代码质量、自动检查、测试覆盖率和浏览器行为。自定义智能体可以协调这一 QA 流程，并提供可复用的报告。

## 什么是自定义智能体？

自定义智能体是通过 Markdown 配置文件定义的 Copilot 专用版本。配置文件说明智能体的用途、指令和可用工具。本研讨会会在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

之前使用的自定义项各有用途：存储库指令说明团队标准；`quality-checks` 技能封装可重复执行的检查；Playwright MCP 提供浏览器工具；QA 配置文件则指导 Copilot 如何结合这些能力评估需求并报告发现。它不会替代这些功能，也不需要另开对话。

## 创建 QA 配置

创建功能 PR 前，让 Copilot 创建可重复使用的 QA 配置。该配置将说明 QA 应执行哪些检查，以及必须遵循哪些限制。

1. 返回 Codespace，并确认筛选功能对话处于 Interactive 模式。
2. 让默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置文件

使用新智能体前，先检查配置，确认 Copilot 捕获了预期的 QA 流程和边界。这样可避免智能体在你只希望验证功能时进行不完整或范围过大的修改。

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 为必填项；`name` 是可选的，但添加后可以为智能体提供明确的显示名称。
3. 阅读配置文件中的指令，确认 QA 会先查看需求、遵循存储库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持证据、修改实现代码前会先询问，而且不会提交更改或创建拉取请求。
5. 如果生成的配置遗漏任何职责或边界，请先让默认智能体修改，然后再继续。

## 根据议题运行 QA

创建配置文件后，Copilot CLI 会在对话启动时加载项目智能体。恢复同一个筛选功能对话，然后选择 QA，以便它使用已有的议题和计划决策。

1. 使用以下提示启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 刚创建的智能体可能不会立即出现在可用智能体列表中，但仍然可以使用上面的命令启用。

2. 使用以下提示让 QA 智能体审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体会开始工作。
4. 完成后，阅读它提供的报告。

## 总结和后续步骤

你已将可重复使用的专用角色加入工作流程并审查了它的工作。本课中，你：

- 了解自定义智能体如何结合指令、技能和 MCP 工具。
- 创建并检查了可重复使用的质量保证配置。
- 选择 QA 智能体，并根据筛选议题审查它的发现。

实现、技能更新、QA 配置文件、测试和验证报告现已准备就绪。接下来将它们[汇总到功能 PR 中，并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
