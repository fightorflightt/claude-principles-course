# Claude 原理 Resources

## Knowledge

- [Learn Claude Code 中文教程](https://learn.shareai.run/zh/)
  主参考课程。使用场景：按 20 节主线学习 Claude Code-like agent 的核心机制。
- [learn-claude-code GitHub 仓库](https://github.com/shareAI-lab/learn-claude-code)
  课程源码与示例实现。使用场景：核对每节课的原始技术目标、目录和示例代码。
- [s01: The Agent Loop](https://raw.githubusercontent.com/shareAI-lab/learn-claude-code/main/docs/zh/s01-the-agent-loop.md)
  第 1 课原文。使用场景：理解 Agent Loop 的最小结构：消息、工具调用、工具结果、退出条件。
- [s02: Tool Use](https://github.com/shareAI-lab/learn-claude-code/blob/main/docs/zh/s02-tool-use.md)
  第 2 课原文。使用场景：理解新增工具时，核心循环不变，只新增工具定义、处理函数和分发规则。
- [s03: Permission](https://github.com/shareAI-lab/learn-claude-code/tree/main/s03_permission)
  第 3 课原文与源码。使用场景：理解工具执行前的权限管线：硬拒绝、规则匹配、用户审批。
- [s04: Hooks](https://github.com/shareAI-lab/learn-claude-code/tree/main/s04_hooks)
  第 4 课源码。使用场景：理解如何把权限、日志、输出检查、停止摘要等扩展逻辑挂到固定事件点上。
- [s05: TodoWrite](https://github.com/shareAI-lab/learn-claude-code/tree/main/s05_todo_write)
  第 5 课来源。使用场景：这一课只讲一个问题：当任务超过三步时，为什么 Agent 必须先列计划，再动手执行。
- [s06: Subagent](https://github.com/shareAI-lab/learn-claude-code/tree/main/s06_subagent)
  第 6 课来源。使用场景：这一课只讲一个问题：为什么复杂任务不能都塞进一个对话里，而要拆成独立子任务。
- [s07: Skill Loading](https://github.com/shareAI-lab/learn-claude-code/tree/main/s07_skill_loading)
  第 7 课来源。使用场景：这一课只讲一个问题：为什么 Agent 不能把所有知识一次性塞进提示词，而要按需加载技能。
- [s08: Context Compact](https://github.com/shareAI-lab/learn-claude-code/tree/main/s08_context_compact)
  第 8 课来源。使用场景：这一课只讲一个问题：为什么长对话一定要压缩上下文，以及怎样压缩才不丢主线。
- [s09: Memory](https://github.com/shareAI-lab/learn-claude-code/tree/main/s09_memory)
  第 9 课来源。使用场景：这一课只讲一个问题：上下文压缩会丢细节，为什么还需要一层长期记忆。
- [s10: System Prompt](https://github.com/shareAI-lab/learn-claude-code/tree/main/s10_system_prompt)
  第 10 课来源。使用场景：这一课只讲一个问题：为什么系统提示词不应该写死，而要根据场景动态拼装。
- [s11: Error Recovery](https://github.com/shareAI-lab/learn-claude-code/tree/main/s11_error_recovery)
  第 11 课来源。使用场景：这一课只讲一个问题：Agent 遇到错误时，为什么应该分类恢复，而不是直接失败。
- [s12: Task System](https://github.com/shareAI-lab/learn-claude-code/tree/main/s12_task_system)
  第 12 课来源。使用场景：这一课只讲一个问题：当目标很大、周期很长时，为什么仅靠 TodoWrite 不够。
- [s13: Background Tasks](https://github.com/shareAI-lab/learn-claude-code/tree/main/s13_background_tasks)
  第 13 课来源。使用场景：这一课只讲一个问题：慢命令、长测试、长下载，为什么不应该卡住 Agent 主流程。
- [s14: Cron Scheduler](https://github.com/shareAI-lab/learn-claude-code/tree/main/s14_cron_scheduler)
  第 14 课来源。使用场景：这一课只讲一个问题：当工作不是用户立刻触发，而是按时间触发时，Agent 需要什么机制。
- [s15: Agent Teams](https://github.com/shareAI-lab/learn-claude-code/tree/main/s15_agent_teams)
  第 15 课来源。使用场景：这一课只讲一个问题：复杂工作为什么需要多个 Agent 组队，而不是一个 Agent 从头干到尾。
- [s16: Team Protocols](https://github.com/shareAI-lab/learn-claude-code/tree/main/s16_team_protocols)
  第 16 课来源。使用场景：这一课只讲一个问题：多个 Agent 会说话还不够，为什么还要结构化协议。
- [s17: Autonomous Agents](https://github.com/shareAI-lab/learn-claude-code/tree/main/s17_autonomous_agents)
  第 17 课来源。使用场景：这一课只讲一个问题：Agent 团队如何从“等 Lead 分配”进化到“自己看板、自己认领”。
- [s18: Worktree Isolation](https://github.com/shareAI-lab/learn-claude-code/tree/main/s18_worktree_isolation)
  第 18 课来源。使用场景：这一课只讲一个问题：多个 Agent 同时改文件时，为什么必须各干各的，互不干扰。
- [s19: MCP Tools](https://github.com/shareAI-lab/learn-claude-code/tree/main/s19_mcp_plugin)
  第 19 课来源。使用场景：这一课只讲一个问题：Agent 怎么用标准协议接入别人写的工具，而不是每接一个系统都重写一遍。
- [s20: Comprehensive Agent](https://github.com/shareAI-lab/learn-claude-code/tree/main/s20_comprehensive)
  第 20 课来源。使用场景：最后一课只讲一个问题：前 19 课看似很多机制，为什么最后仍然归到同一个 Agent Loop。
- [Anthropic Messages API: Tool use](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/overview)
  Anthropic 官方工具调用文档。使用场景：核对工具调用、工具结果回传和 stop_reason 等机制。

## Wisdom (Communities)

- [Anthropic Discord](https://www.anthropic.com/discord)
  Anthropic 官方社区入口。使用场景：遇到 Claude 工具调用、Agent 产品设计、Claude Code 体验问题时，观察真实开发者讨论。
- [GitHub Discussions: learn-claude-code](https://github.com/shareAI-lab/learn-claude-code/discussions)
  课程相关讨论区。使用场景：查看其他学习者对课程实现和概念的提问。

## Gaps

- 后续课程需要逐课补充更精确的官方来源，尤其是权限、MCP、子 Agent、上下文压缩和记忆机制。
