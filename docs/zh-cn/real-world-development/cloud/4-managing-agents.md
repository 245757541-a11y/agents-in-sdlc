---
title: "练习 4：监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两节练习中，你让 Copilot 云智能体处理了三项改善用户体验和增加功能的任务。云智能体虽然能够异步自主工作，但监控任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心，可以查看所有包含未关闭拉取请求（PR）的智能体任务，检查已执行的操作，还可以引导正在进行的会话。

本课将学习如何：

- 查看智能体页面并监控云智能体任务。
- 引导进行中的会话，要求添加额外功能。

## 场景

将任务分配给智能体以创建高对比度模式后，团队意识到也可以顺便添加浅色模式。既然正在更新网站样式并添加切换功能，同时实现这项功能很合理。现在要引导智能体，同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务状态。

1. 转到 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。你应该能看到分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，其中可能包括：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 当前的工作状态和采用的方法而变化。

4. 同时留意右侧显示的拉取请求（PR）面板。可在此查看 PR 和已更改的文件，以便进一步监控。

## 引导云智能体

现在已经了解正在运行的任务，接下来要求 Copilot 在实现高对比度模式时，也添加浅色模式切换开关。

1. 选择涉及添加高对比度模式的会话。具体标题会因 Copilot 采用的名称和当前工作状态而异。

    ![智能体控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始执行任务。出现与以下内容相似的消息时，就说明已进入此阶段。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面上的云智能体任务截图，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 查看 Copilot 的确认消息，确认它已将新要求加入工作流程。

## 等待 Copilot 完成

与之前一样，Copilot 会继续处理更新后的任务！它会先完成发送消息时正在执行的具体步骤，然后把新要求纳入工作流程。

与之前一样，这可能需要几分钟。此时可以暂停一下，回顾目前学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot 云智能体任务的中心位置。在这里可以跟踪所有正在进行和已完成的任务、审查已执行的工作，也可以引导进行中的任务，调整范围或补充说明。

本课学习了以下内容：

- 使用智能体控制中心和智能体页面监控云智能体任务。
- 引导进行中的会话，要求添加额外功能。

Copilot 正在完成无障碍功能，接下来将学习如何[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
