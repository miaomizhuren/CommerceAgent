# CommerceAgent 部署与验收

采用 Docker Compose + Ubuntu 本地应用的混合部署。不要删除现有容器、数据卷、MySQL 会话或 Milvus 知识库，也不要把 `.env` 发给聊天或提交 Git。

1. 检查 Docker Desktop、WSL 2 Ubuntu、`uv`、`make`，进入项目目录。
2. 新机器运行 `uv sync`；当前已部署电脑可设置 `UV_NO_SYNC=1` 复用 `.venv`。若变更依赖，需先重新同步并校验 `uv.lock`。
3. 如果没有 `.env`，从 `.env.example` 创建，用户在本机填入 `CHAT_BASE_URL`、`CHAT_MODEL`、`CHAT_API_KEY`、`EMBED_API_KEY`、`RERANK_API_KEY`。不得输出密钥。
4. `docker compose up -d`，用 `docker compose ps` 确认 MySQL、etcd、MinIO、Milvus 全部 healthy。MySQL 仅在新数据卷首次启动时执行 `sql/` 初始化。
5. 仅在确认演示数据确实缺失且没有用户业务数据时执行 `make seed`、`make seed-conv`。这两个脚本会替换特定示例记录。
6. 首次建库运行 `make kb-build`、`make kb-vectorize`；确认 MySQL `knowledge_chunks` 与 Milvus 条数大于 0。已有知识块不要重置。
7. `make dev` 启动两台 MCP Server 和 FastAPI；访问 <http://localhost:8000>，首页应返回 200。
8. 提问“订单 1001 的物流到哪了”，要求实际 `tool_calls` 包含 `query_order`、`query_logistics`，`tool_results` 两项成功，页面显示两个调用标记。审计表 `tool_audit_logs` 可复核来源与状态。
9. 检查 `/api/kb/search`、`/api/rag-eval/overview`、`/api/observability/overview`。生成式评估和 Langfuse 需要各自上游或可选栈可用；无法运行时明确标记未验证。

停止本地进程用 `make dev-down`，停基础容器用 `docker compose stop`。不要使用 `docker compose down -v` 或 `docker volume prune`。
