# -CrewAI-
协作架构，通过 YAML 驱动的角色与任务配置实现 Agent 行为的声明式管理，利用 Sequential Process自动编排多步研究-分析任务流并实现上下文跨 Agent 传递
## 🧠 系统架构

```
┌─────────────────────────────────────────────────┐
│              FastAPI 服务层 (main.py)             │
│                                                  │
│  POST /v1/chat/completions                      │
│  ├── 流式响应 (SSE)                              │
│  └── 非流式响应 (JSON)                           │
│                                                  │
│  Pydantic 数据校验 · lifespan 生命周期管理        │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│           CrewAI 协作层 (crew.py)                │
│                                                  │
│  ┌──────────┐    Sequential     ┌────────────┐  │
│  │Researcher │ ──── Process ──→ │  Reporting  │  │
│  │  研究员   │                  │  Analyst    │  │
│  │           │   上下文自动传递   │  报告分析员  │  │
│  └──────────┘                  └────────────┘  │
│                                                  │
│  YAML 驱动：agents.yaml + tasks.yaml             │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│              模型后端层 (lifespan)               │
│                                                  │
│  ┌──────────┐  ┌──────────────┐  ┌───────────┐ │
│  │  OpenAI  │  │   通义千问     │  │  Ollama   │ │
│  │GPT-4o-mini│  │  (OneAPI)   │  │ 本地模型   │ │
│  └──────────┘  └──────────────┘  └───────────┘ │
│                                                  │
│  启动时动态加载，三套后端统一切换                   │
└─────────────────────────────────────────────────┘
```

---

## ✨ 核心特性

### 1. 多智能体协作

- **Researcher（研究员）**：负责深度调研，挖掘指定主题的前沿发展，输出结构化信息要点
- **Reporting Analyst（报告分析员）**：接收研究员上下文，将信息扩展为完整章节报告

### 2. YAML 声明式配置

Agent 角色定义 (`config/agents.yaml`)：
```yaml
researcher:
  role: "{topic} Senior Data Researcher"
  goal: "Uncover cutting-edge developments in {topic}"
  backstory: "You're a seasoned researcher with a knack for uncovering the latest..."

reporting_analyst:
  role: "{topic} Reporting Analyst"
  goal: "Create detailed reports based on {topic} data analysis and research findings"
  backstory: "You're a meticulous analyst with a keen eye for detail..."
```

Task 任务定义 (`config/tasks.yaml`)：
```yaml
research_task:
  description: "Conduct a thorough research about {topic}..."
  expected_output: "A list with 10 bullet points of the most relevant information about {topic}"
  agent: researcher

reporting_task:
  description: "Review the context you got and expand each topic into a full section..."
  expected_output: "A fully fledge reports with the mains topics..."
  agent: reporting_analyst
```

### 3. OpenAI 兼容 API + SSE 流式传输

```bash
curl -X POST http://localhost:8012/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "AI大模型的最新发展趋势"}],
    "stream": false
  }'
```

| 模式 | 实现方式 | 适用场景 |
|------|----------|----------|
| **非流式** | JSONResponse + Pydantic 校验 | 批量调用、结果完整性要求高 |
| **流式 (SSE)** | StreamingResponse + `text/event-stream` | 实时反馈、前端对话界面 |

### 4. 三模型后端统一切换

项目启动时通过 `MODEL_TYPE` 环境变量一键切换：

| MODEL_TYPE | 后端 | 适用场景 |
|------------|------|----------|
| `openai` | GPT-4o-mini（代理） | 最佳效果，外网环境 |
| `oneapi` | 通义千问 qwen-max | 国产合规，中文优化 |
| `ollama` | Llama 3.1 / Qwen 2 等 | 完全离线，零成本 |

通过 FastAPI `lifespan` 钩子在启动时动态加载对应环境变量，无需重启即可切换。

### 5. 四种运行模式 (`testCrew.py`)

| 模式 | 功能 | 使用场景 |
|------|------|----------|
| **run** | 标准执行 | 生产使用 |
| **train** | 多轮迭代训练 | 优化 Agent 表现 |
| **replay** | 从指定 task_id 回放 | 调试错误、复现结果 |
| **test** | 批量测试评估 | 评估模型切换效果 |

### 6. Pydantic 数据校验

请求/响应体全部使用 Pydantic 强类型校验，避免运行时数据结构错误：

```python
class ChatCompletionRequest(BaseModel):
    messages: List[Message]
    stream: Optional[bool] = False

class ChatCompletionResponse(BaseModel):
    id: str
    object: str = "chat.completion"
    created: int
    choices: List[ChatCompletionResponseChoice]
