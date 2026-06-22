<p align="center">
  <strong>AI Agent Skills Collection</strong><br>
  <strong>AI Agent 技能集合</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License: MIT">
  <img src="https://img.shields.io/badge/Skills-6大类-blue.svg" alt="6 Categories">
  <a href="https://github.com/VokoForge/voko-skills/stargazers"><img src="https://img.shields.io/github/stars/VokoForge/voko-skills?style=social" alt="GitHub stars"></a>
</p>

---

## Voko Skills — AI Agent 技能集合

**为AI Agent设计的标准化技能模块库，覆盖自动化、隔离、知识、工具、子代理和记忆六大领域。**

*A standardized skill module library for AI Agents — covering automation, isolation, knowledge, tools, sub-agents, and memory.*

---

## 技能列表 / Skills List

### 1. Automations (自动化循环)

| 技能 / Skill | 描述 / Description |
|-------------|---------------------|
| **Scheduled Trigger** | 基于时间表的自动任务触发 / Time-scheduled automatic task triggering |
| **Event-Driven Loop** | 事件驱动的闭环执行引擎 / Event-driven closed-loop execution engine |
| **Chain Execution** | 多步骤链式任务编排 / Multi-step chained task orchestration |
| **Conditional Branching** | 条件分支与动态路由 / Conditional branching and dynamic routing |

### 2. Worktrees (并行隔离)

| 技能 / Skill | 描述 / Description |
|-------------|---------------------|
| **Parallel Workspace** | 为每个Agent创建独立并行工作空间 / Create isolated parallel workspaces for each Agent |
| **Branch Isolation** | 分支级别的任务隔离与合并 / Branch-level task isolation and merging |
| **Conflict Resolution** | 自动冲突检测与解决策略 / Automatic conflict detection and resolution |
| **Resource Sandboxing** | 资源级别的沙箱隔离 / Resource-level sandbox isolation |

### 3. Skills (知识持久化)

| 技能 / Skill | 描述 / Description |
|-------------|---------------------|
| **Skill Definition** | 标准化技能定义与封装 / Standardized skill definition and encapsulation |
| **Version Management** | 技能版本控制与回滚 / Skill version control and rollback |
| **Cross-Agent Sharing** | 跨Agent技能共享与复用 / Cross-Agent skill sharing and reuse |
| **Skill Registry** | 技能注册中心与发现服务 / Skill registry and discovery service |

### 4. Plugins & Connectors (外部工具接入)

| 技能 / Skill | 描述 / Description |
|-------------|---------------------|
| **MCP Connector** | 基于MCP协议的外部工具接入 / External tool integration via MCP protocol |
| **API Adapter** | REST/GraphQL API适配器 / REST/GraphQL API adapters |
| **Webhook Handler** | Webhook接收与处理 / Webhook receiving and processing |
| **Auth Manager** | 统一认证与权限管理 / Unified authentication and permission management |

### 5. Sub-agents (子代理架构)

| 技能 / Skill | 描述 / Description |
|-------------|---------------------|
| **Task Delegation** | 任务分解与子代理委派 / Task decomposition and sub-agent delegation |
| **Hierarchical Orchestration** | 层级式子代理编排 / Hierarchical sub-agent orchestration |
| **Result Aggregation** | 子代理结果聚合与合并 / Sub-agent result aggregation and merging |
| **Health Monitoring** | 子代理健康监控与自动恢复 / Sub-agent health monitoring and auto-recovery |

### 6. Memory (记忆系统)

| 技能 / Skill | 描述 / Description |
|-------------|---------------------|
| **Short-Term Memory** | 会话级短期记忆管理 / Session-level short-term memory management |
| **Long-Term Memory** | 持久化长期记忆存储 / Persistent long-term memory storage |
| **Shared Memory** | 跨Agent共享记忆空间 / Cross-Agent shared memory space |
| **Context Compression** | 上下文压缩与智能摘要 / Context compression and intelligent summarization |

---

## 快速使用 / Quick Usage

```bash
# Browse available skills
ls skills/

# Use a specific skill in your Agent
import { ScheduledTrigger } from '@voko/skills/automations'
import { ParallelWorkspace } from '@voko/skills/worktrees'
import { MCPConnector } from '@voko/skills/plugins'

# Or via configuration
# Add to your Agent's skill configuration
skills:
  - name: scheduled-trigger
    category: automations
  - name: parallel-workspace
    category: worktrees
  - name: mcp-connector
    category: plugins
```

---

## Related Projects from VokoForge

| Project | Description |
|---------|-------------|
| [rexloop](https://github.com/VokoForge/rexloop) | M-LOOP Framework — 1 Rex Hub + 4 Feedback Loops + 7 Quality Gates |
| [loop-engineering](https://github.com/VokoForge/loop-engineering) | Loop Engineering 橙皮书 — 从提示词到闭环工程方法论 |
| [managing-ai-agents](https://github.com/VokoForge/managing-ai-agents) | "给AI当老板" — 21章AI Agent团队搭建实战手册 |
| [ai-prism](https://github.com/VokoForge/ai-prism) | AI Prism — 多维视角下的AI工程实践 |

---

## License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">
  Built by <strong>VokoForge</strong> · Open Source · Community Driven
</p>
