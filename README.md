# Agent Coordinator Skill

多 agent 任务协调工具，用于多 agent 协作场景。

## 功能

- ✅ 其他 agent 向 main agent 汇报任务状态
- ✅ Main agent 在 heartbeat 时检查停滞任务
- ✅ 支持任务状态：pending / in_progress / completed / blocked / failed
- ✅ 支持任务优先级和依赖关系
- ✅ 集中式状态管理（`~/.openclaw/shared/task-tracker/`）

## 使用场景

适用于以下场景：
- 多 agent 协作，需要一个协调者
- 需要追踪 agent 的任务进度
- 需要自动检测和催促停滞的任务

## 快速开始

### 1. 安装 Skill

```bash
cd ~/.openclaw/skills
clawhub install agent-coordinator
```

### 2. 配置 Main Agent

编辑 `~/.openclaw/workspace/HEARTBEAT.md`，添加任务检查章节：

```markdown
## 任务检查（task-tracker skill）

检查各 agents 的任务状态：

1. 读取 ~/.openclaw/shared/task-tracker/*.json
2. 找出超过 2 小时未更新的 in_progress 任务
3. 催促对应 agent 继续
```

### 3. 配置其他 Agents

为每个需要任务追踪的 agent 编辑 `AGENTS.md`，添加任务状态管理章节：

```markdown
## 任务状态管理

向 main agent 汇报：
- TASK_START: 开始任务
- TASK_UPDATE: 更新进度
- TASK_COMPLETE: 完成任务
```

需要配置的 agents：content-creator, memory-researcher, website-presenter 等

详细说明见 [SKILL.md](SKILL.md)

## 消息格式

### 开始任务
```
TASK_START: 任务名称, priority=high/medium/low
```

### 更新进度
```
TASK_UPDATE: 任务名称, status=in_progress, notes=进度详情
```

### 完成任务
```
TASK_COMPLETE: 任务名称, output_path=输出文件路径
```

## 状态文件

位置：`~/.openclaw/shared/task-tracker/{agentId}.json`

格式：
```json
{
  "agentId": "content-creator",
  "tasks": [
    {
      "id": "task_20260313_001",
      "name": "撰写文章",
      "status": "in_progress",
      "priority": "high",
      "startedAt": "2026-03-13T08:00:00Z",
      "lastUpdated": "2026-03-13T09:30:00Z",
      "notes": "已完成 50%"
    }
  ]
}
```

## 工作流程

```
其他 agent (content-creator)
    ↓ TASK_START 消息
Main Agent
    ↓ 解析并更新状态
~/.openclaw/shared/task-tracker/content-creator.json
    ↓ 30 分钟后 heartbeat
Main Agent
    ↓ 检查停滞任务
    ↓ 催促对应 agent
Content-Creator Agent
    ↓ TASK_UPDATE 消息
Main Agent
    ↓ 更新状态
...
```

## 许可证

MIT-0

## 作者

OpenClaw 社区
