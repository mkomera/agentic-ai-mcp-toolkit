# 🤖 Agentic AI MCP Toolkit

A Model Context Protocol (MCP) implementation enabling AI agents to autonomously discover, select, and chain tools across multiple platforms. Build agentic AI systems where LLMs reason about which tools to use and orchestrate complex multi-step workflows.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![MCP](https://img.shields.io/badge/MCP-Protocol-purple)
![LangChain](https://img.shields.io/badge/LangChain-Agents-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 🏗️ Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                   Agentic AI MCP Toolkit                        │
├────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐     ┌──────────────────┐     ┌────────────┐  │
│  │   AI Agent  │────▶│  MCP Orchestrator │────▶│  Tool      │  │
│  │  (LLM +    │     │  (Tool Discovery  │     │  Registry  │  │
│  │   Reasoning)│◀────│   + Selection)    │◀────│  (30+)     │  │
│  └─────────────┘     └──────────────────┘     └────────────┘  │
│         │                                            │          │
│         ▼                                            ▼          │
│  ┌─────────────┐     ┌──────────────────┐     ┌────────────┐  │
│  │  Response   │     │   Multi-Transport │     │  Platform  │  │
│  │  Generation │     │   (SSE + REST +   │     │  Adapters  │  │
│  │             │     │    stdio)         │     │            │  │
│  └─────────────┘     └──────────────────┘     └────────────┘  │
│                                                                  │
│  Platforms: Git │ Project Mgmt │ Databases │ Documents │ APIs   │
└────────────────────────────────────────────────────────────────┘
```

---

## ✨ Features

- **Model Context Protocol** — Standard protocol for AI-tool communication
- **30+ Built-in Tools** — Git operations, project management, database queries, document search
- **Multi-Transport** — SSE (Server-Sent Events), REST API, stdio for IDE integration
- **Autonomous Tool Selection** — LLM decides which tools to use based on user intent
- **Tool Chaining** — Multi-step workflows where output of one tool feeds into another
- **Platform Adapters** — Extensible adapters for any API (Git, Jira, databases, etc.)
- **Conversation Context** — Maintains context across tool calls within a session
- **OpenAI-Compatible** — Function calling interface compatible with OpenAI/Claude/Bedrock

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/mkomera/agentic-ai-mcp-toolkit.git
cd agentic-ai-mcp-toolkit

# Install
pip install -r requirements.txt

# Configure
cp .env.example .env
# Add your LLM API keys and platform tokens

# Run MCP Server
python -m mcp_server.main --transport sse --port 8080

# Run Chat UI (optional)
python -m chat_ui.app --port 5000
```

---

## 📁 Project Structure

```
agentic-ai-mcp-toolkit/
├── mcp_server/
│   ├── main.py                 # MCP server entry point
│   ├── protocol.py             # MCP protocol implementation
│   ├── transport/
│   │   ├── sse.py              # Server-Sent Events transport
│   │   ├── rest.py             # REST API transport
│   │   └── stdio.py            # stdio for IDE integration
│   ├── tools/
│   │   ├── registry.py         # Tool registration & discovery
│   │   ├── git_tools.py        # Git operations (repos, branches, PRs, commits)
│   │   ├── project_tools.py    # Project management (issues, work items, boards)
│   │   ├── database_tools.py   # Database queries (SQL, NoSQL)
│   │   ├── document_tools.py   # Document search & retrieval
│   │   └── custom_tool.py      # Base class for custom tools
│   └── orchestrator/
│       ├── agent.py            # LLM agent with tool-calling
│       ├── planner.py          # Multi-step plan generation
│       └── executor.py         # Tool execution with error handling
├── chat_ui/
│   ├── app.py                  # FastAPI chat interface
│   ├── templates/
│   └── static/
├── adapters/
│   ├── github_adapter.py       # GitHub API integration
│   ├── gitlab_adapter.py       # GitLab API integration
│   ├── jira_adapter.py         # Jira integration
│   └── sql_adapter.py          # SQL database adapter
├── examples/
│   ├── basic_agent.py          # Simple tool-calling agent
│   ├── multi_step_workflow.py  # Complex chained operations
│   └── custom_tool_example.py  # How to add your own tools
├── tests/
├── requirements.txt
├── Dockerfile
└── README.md
```

---

## 💡 Usage Examples

### Basic Agent with Tool Calling

```python
from mcp_server.orchestrator.agent import MCPAgent

agent = MCPAgent(
    llm_provider="bedrock",  # or "openai", "azure"
    tools=["git_tools", "project_tools", "database_tools"]
)

# Agent autonomously decides which tools to use
response = agent.run("Find all open bugs in the authentication module and check if there are related recent commits")

# Agent will:
# 1. Use project_tools.search_issues(query="authentication", status="open", type="bug")
# 2. Use git_tools.search_commits(query="authentication", days=7)
# 3. Correlate results and generate summary
print(response.answer)
print(response.tools_used)  # ['search_issues', 'search_commits']
print(response.steps)       # Reasoning chain
```

### Multi-Step Workflow

```python
# Agent chains multiple tools autonomously
response = agent.run("""
    Review the latest pull request in the payments service,
    check if it has any related open issues,
    and summarize the code changes with potential risks
""")

# Agent autonomously executes:
# Step 1: git_tools.list_pull_requests(repo="payments-service", status="open")
# Step 2: git_tools.get_pr_diff(pr_id=latest_pr_id)
# Step 3: project_tools.search_issues(related_to=pr_id)
# Step 4: LLM analyzes diff + issues → generates risk summary
```

### Custom Tool Creation

```python
from mcp_server.tools.custom_tool import BaseTool

class MonitoringTool(BaseTool):
    name = "check_service_health"
    description = "Check the health status of a microservice"
    
    parameters = {
        "service_name": {"type": "string", "description": "Name of the service"},
        "include_metrics": {"type": "boolean", "default": False}
    }
    
    def execute(self, service_name: str, include_metrics: bool = False):
        # Your implementation
        health = self.http_client.get(f"http://{service_name}/health")
        return {"status": health.status_code, "response": health.json()}

# Register
agent.register_tool(MonitoringTool())
```

---

## 🔧 Built-in Tools (30+)

| Category | Tools |
|----------|-------|
| **Git** | list_repos, get_repo, search_code, list_branches, list_prs, get_pr_diff, list_commits, create_branch |
| **Project Mgmt** | list_issues, create_issue, update_issue, search_work_items, list_boards, get_sprint |
| **Database** | execute_query, list_tables, describe_schema, search_records |
| **Documents** | search_docs, get_document, ingest_document, list_collections |
| **Pipelines** | list_pipelines, get_pipeline_status, trigger_pipeline, get_logs |
| **Monitoring** | check_health, get_metrics, search_logs, create_alert |

---

## 🌐 Transport Options

```python
# SSE (for web clients)
python -m mcp_server.main --transport sse --port 8080

# REST (for API integration)
python -m mcp_server.main --transport rest --port 8080

# stdio (for VS Code / IDE extensions)
python -m mcp_server.main --transport stdio
```

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Tool Discovery | < 10ms |
| Average Tool Execution | 200-500ms |
| Multi-step Workflow (3 tools) | 2-4s |
| Concurrent Sessions | 100+ |
| Supported LLM Providers | Bedrock, OpenAI, Azure, Local |

---

## 🤝 Contributing

Contributions welcome! Especially:
- New platform adapters (Slack, Confluence, etc.)
- Additional tool implementations
- Performance optimizations
- Documentation improvements

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
