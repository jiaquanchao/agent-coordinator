---
name: agent-coordinator
description: Multi-agent task coordination for main agent. Other agents report task status to main, and main checks for stalled tasks during heartbeat.
---

# Agent Coordinator

多 agent 任务协调工具。其他 agent 向 main agent 汇报任务状态，main agent 在 heartbeat 时检查停滞任务并协调执行。

---

## 安装后配置

### 1. 配置 main agent

编辑 `~/.openclaw/workspace/HEARTBEAT.md`，在文件末尾添加以下内容：

```markdown
## 任务检查（agent-coordinator skill）

检查各 agents 的任务状态：

1. 读取 `~/.openclaw/shared/task-tracker/*.json`（如果目录不存在则跳过）
2. 找出状态为 `in_progress` 且超过 2 小时未更新的任务
3. 对停滞的任务，使用 `sessions_send` 催促对应的 agent 继续，消息格式：
   ```
   催促：任务 "[任务名称]" 已停滞 [X] 小时，请继续执行
   ```
4. 如果某个 agent 超过 4 小时无任何汇报，主动发送 "QUERY_STATUS" 查询
```

### 2. 配置各个 agents

为每个需要任务追踪的 agent 编辑 `AGENTS.md`，添加以下章节：

```markdown
## 任务状态管理

### 任务生命周期

当你在执行任务时，必须向 main agent 汇报状态：

**开始新任务：**
```
sessions_send("agent:main:main", "TASK_START: 任务名称, priority=high/medium/low")
```

**更新任务进度：**
```
sessions_send("agent:main:main", "TASK_UPDATE: 任务名称, status=in_progress/completed/blocked, notes=进度详情")
```

**完成任务：**
```
sessions_send("agent:main:main", "TASK_COMPLETE: 任务名称, output_path=输出文件路径")
```

**任务失败：**
```
sessions_send("agent:main:main", "TASK_FAILED: 任务名称, error=错误信息")
```

**任务被阻塞：**
```
sessions_send("agent:main:main", "TASK_BLOCKED: 任务名称, reason=阻塞原因")
```

### 示例

```python
# 开始撰写文章
sessions_send("agent:main:main", "TASK_START: 撰写 AI 框架文章, priority=high")

# 50% 进度
sessions_send("agent:main:main", "TASK_UPDATE: 撰写 AI 框架文章, status=in_progress, notes=已完成 50%")

# 完成任务
sessions_send("agent:main:main", "TASK_COMPLETE: 撰写 AI 框架文章, output_path=~/.openclaw/shared/content/drafts/2026-03-13.md")
```

### 响应状态查询

如果收到来自 main agent 的 "QUERY_STATUS" 消息，请按以下格式回复：
```
TASK_REPORT:
- 任务1 (状态, 进度%)
- 任务2 (状态)
```

状态可选：pending | in_progress | completed | blocked | failed
```

需要更新的 agents：
- content-creator
- memory-researcher
- website-presenter
- report-generator
- trend-watcher
- okr-manager

---

## 消息格式规范

### 发送给 main agent 的消息

#### TASK_START
格式：`TASK_START: 任务名称, priority=high/medium/low, dependencies=[依赖列表]`

示例：
- `TASK_START: 撰写文章, priority=high`
- `TASK_START: 生成报告, priority=medium, dependencies=[memory-researcher 的报告]`

#### TASK_UPDATE
格式：`TASK_UPDATE: 任务名称, status=in_progress/completed/blocked, notes=备注`

示例：
- `TASK_UPDATE: 撰写文章, status=in_progress, notes=已完成 50%`
- `TASK_UPDATE: 生成报告, status=blocked, notes=等待数据源`

#### TASK_COMPLETE
格式：`TASK_COMPLETE: 任务名称, output_path=输出文件路径`

示例：
- `TASK_COMPLETE: 撰写文章, output_path=~/.openclaw/shared/content/drafts/2026-03-13.md`

#### TASK_FAILED
格式：`TASK_FAILED: 任务名称, error=错误信息`

示例：
- `TASK_FAILED: 生成报告, error=API 请求超时`

#### TASK_BLOCKED
格式：`TASK_BLOCKED: 任务名称, reason=阻塞原因`

示例：
- `TASK_BLOCKED: 生成报告, reason=等待 memory-researcher 的研究报告`

---

## 状态文件格式

### 位置
`~/.openclaw/shared/task-tracker/{agentId}.json`

### JSON 结构

```json
{
  "agentId": "content-creator",
  "tasks": [
    {
      "id": "task_20260313_001",
      "name": "撰写 AI 框架文章",
      "status": "in_progress",
      "priority": "high",
      "dependencies": [],
      "startedAt": "2026-03-13T08:00:00Z",
      "lastUpdated": "2026-03-13T09:30:00Z",
      "outputPath": null,
      "notes": "已完成 50%"
    }
  ]
}
```

### 状态枚举

- `pending` - 待处理
- `in_progress` - 进行中
- `completed` - 已完成
- `blocked` - 被阻塞
- `failed` - 失败

---

## Main Agent 使用指南

### 解析消息

当收到其他 agent 发送的状态消息时：

1. 解析消息类型（TASK_START, TASK_UPDATE, TASK_COMPLETE, TASK_FAILED, TASK_BLOCKED）
2. 提取任务名称和其他参数
3. 更新对应 agent 的状态文件 `~/.openclaw/shared/task-tracker/{agentId}.json`
4. 如果目录不存在，先创建：`mkdir -p ~/.openclaw/shared/task-tracker`

### 更新状态文件

使用 `write` 工具更新 JSON 文件：

```python
# 读取现有状态
existing = read_json("~/.openclaw/shared/task-tracker/content-creator.json")

# 更新或创建任务
existing["tasks"] = update_or_create_task(existing["tasks"], task_data)

# 写回文件
write_file("~/.openclaw/shared/task-tracker/content-creator.json", json.dumps(existing, indent=2))
```

### 检查停滞任务（heartbeat）

```python
# 读取所有状态文件
stale_tasks = []
for file in glob("~/.openclaw/shared/task-tracker/*.json"):
    status_data = read_json(file)
    agent_id = status_data["agentId"]
    
    for task in status_data["tasks"]:
        if task["status"] == "in_progress":
            age = current_time() - task["lastUpdated"]
            if age > 2 hours:
                stale_tasks.append({
                    "agent": agent_id,
                    "task": task["name"],
                    "age": age
                })

# 催促停滞的任务
for item in stale_tasks:
    message = f"催促：任务 \"{item['task']}\" 已停滞 {item['age']} 小时，请继续执行"
    sessions_send(f"agent:{item['agent']}:main", message)
```

---

## 故障排查

### 状态文件未创建

原因：目录不存在或无写入权限

解决：
```bash
mkdir -p ~/.openclaw/shared/task-tracker
chmod 755 ~/.openclaw/shared/task-tracker
```

### Agent 未汇报

原因：
1. Agent 的 AGENTS.md 未添加任务状态管理章节
2. Agent 未调用 sessions_send 汇报
3. Main agent 未收到消息

解决：检查对应 agent 的 AGENTS.md 和会话日志

### Heartbeat 未检查

原因：HEARTBEAT.md 未添加任务检查章节

解决：参考"安装后配置"第 1 步
