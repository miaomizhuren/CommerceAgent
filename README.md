# CommerceAgent · 智能电商客服系统

> **模拟历史说明**：本仓库 2026 年 6–9 月的提交日期和阶段拆分用于个人 Codex/Git 实验，依据现有代码构造，不代表真实开发时间或作者贡献时间。实际整理时间为 2026 年 11 月。详见 [模拟时间线](docs/SIMULATION_TIMELINE.md)。

## 项目简介

CommerceAgent 是面向电商场景的 Agent 客服项目，提供商品与政策问答、订单和物流查询、售后处理及人工审核闭环。项目使用 LangGraph 编排对话，结合业务工具、MCP 服务与 RAG 知识库完成回答。前端采用原生 HTML、CSS 和 JavaScript。

## 核心功能

- **多轮客服对话**：流式回复、会话切换、上下文摘要、意图识别与指代消解。
- **业务工具调用**：查询订单、商品和物流；工单提交前展示预览并等待用户确认。退款流程按订单与政策进行判断。
- **知识库问答**：混合检索、重排、证据置信度检查、来源引用与证据不足时的拒答。
- **运营后台**：知识库录入、RAG 评估、低置信问题审核、成本与质量观测。
- **可追溯性**：记录工具调用、用户反馈和评估结果；可选接入 Langfuse。

订单 `1001`、`2002` 及物流轨迹是演示数据。聊天页的“转人工”是前端演示交互，尚未接入真实人工坐席。

## 技术栈

| 模块 | 技术 |
| --- | --- |
| API 与流式响应 | Python 3.12、FastAPI、SSE |
| Agent 编排 | LangGraph、LangChain、OpenAI 兼容模型接口 |
| 检索与知识库 | Milvus、向量与 BM25 混合检索、重排模型 |
| 数据持久化 | MySQL、SQLAlchemy、SQLite 会话检查点 |
| 工具集成 | 内置工具、MCP 物流与售后服务 |
| 页面与部署 | 原生 HTML/CSS/JavaScript、Docker Compose、`uv`、Make |
| 观测与测试 | 可选 Langfuse、pytest、检索与裁判评估脚本 |

## 系统架构

```mermaid
flowchart LR
    UI[聊天页与管理页] --> API[FastAPI / SSE]
    API --> GRAPH[LangGraph 客服流程]
    GRAPH --> TOOLS[内置工具与 MCP 服务]
    GRAPH --> RAG[知识检索与质量检查]
    TOOLS --> MYSQL[(MySQL)]
    RAG --> MILVUS[(Milvus)]
    API --> MYSQL
    GRAPH -.可选.-> LF[Langfuse]
```

`app/api/` 提供接口，`app/graph/` 管理状态和分流，`app/core/` 放置模型、记忆、检索与评审能力，`app/tools/` 和 `mcp_servers/` 执行业务查询，`app/kb/` 管理知识入库与向量同步。

## Agent 执行流程

1. 接收用户消息和会话标识，加载历史消息及摘要。
2. 补全上下文中的指代，识别当前意图。
3. 根据意图进入知识问答、订单与物流、退款售后、投诉或兜底路径。
4. 知识路径先检索并检查证据；业务路径由 Agent 按需调用工具。工具调用有步数上限，写入工单前需要用户确认。
5. 返回流式回答、引用与可操作项，记录会话和反馈。

## RAG 检索流程

`data/kb/` 文档按标题和段落切块，写入 MySQL 后标记为待向量化，再同步至 Milvus。问答时将用户问题归一化并扩展检索词，通过向量和 BM25 召回、融合及重排取得候选证据。系统结合置信度与证据充分性检查决定是否生成回答；通过检查的结论必须引用对应证据编号。证据不足时明确告知用户，并将问题送入待审核队列。

更新已有知识库时使用 `make kb-repatch`，随后运行 `make kb-vectorize`。这会按现有块 ID 增量更新；不要为文案调整运行会清空库的 `make kb-reset`。

## 项目目录结构

```text
app/
  api/          HTTP 与 SSE 接口
  core/         提示词、检索、记忆、评审与观测
  db/           数据模型与仓储
  graph/        Agent 状态、节点、分流和执行入口
  kb/           文档切块与 MySQL/Milvus 同步
  static/       聊天页与管理页
  tools/        内置工具与 MCP 客户端
data/kb/        知识库源文档
mcp_servers/    物流和售后 MCP 服务
scripts/        建库、评估与维护脚本
sql/            数据库初始化与迁移脚本
tests/          自动化测试与评估样本
```

## 部署方式

需要 Python 3.12、`uv`、Docker Compose，以及可用的聊天、嵌入和重排模型服务。本项目的现有部署使用 Docker Compose 运行 MySQL、etcd、MinIO 和 Milvus；应用与两台 MCP 服务在主机或 WSL 中运行。

```bash
cd /path/to/CommerceAgent
cp .env.example .env
# 在本机填写 CHAT_*、EMBED_*、RERANK_* 配置
uv sync
docker compose up -d
make kb-build       # 仅首次建库
make kb-vectorize   # 仅首次建库或有待同步块时
make dev
```

访问 `http://localhost:8000`。已有数据库和数据卷可直接复用，不要重新执行 seed 或清库命令。停止应用后可运行 `make mcp-down`；停止基础容器使用 `docker compose stop`。本机验收步骤及依赖检查见 [DEPLOY.md](DEPLOY.md)。

`.env`、虚拟环境、日志与本地数据库已加入 Git 忽略规则。Compose 中的默认口令仅适用于隔离的本地演示，公开部署前必须改为独立密钥，并限制数据库、MinIO 等服务的外部访问。

## 项目展示

| 入口 | 用途 |
| --- | --- |
| `/` | 客服聊天、引用、反馈与工单交互 |
| `/admin` | 管理后台总览 |
| `/kb` | 知识库录入与检索自测 |
| `/rag-eval` | RAG 评估结果 |
| `/review` | 待审问题与知识补充 |
| `/observability` | 质量趋势与成本观测 |

可用“订单 1001 的物流到哪了”“退换货政策是什么”“帮我提交售后工单”等问题展示不同流程。模型回答和外部接口效果取决于本地配置与服务状态。

## 二次开发内容

- 将对外名称、欢迎语、客服话术和后台标题统一为 CommerceAgent。
- 移除猫咪视觉元素，使用蓝灰白企业风格，保留现有页面功能和原生前端结构。
- 清理与产品功能无关的推广内容，整理工程化说明与部署验收步骤。
- 保留原有 LangGraph、RAG、MCP、数据库结构及业务协议；旧容器名、数据库名与本地会话标识继续用于兼容现有部署。

运行 `make test` 可执行测试。知识库与 API 集成测试需要 MySQL、Milvus 等依赖；`make eval-check` 可核对评估集与已入库证据。
