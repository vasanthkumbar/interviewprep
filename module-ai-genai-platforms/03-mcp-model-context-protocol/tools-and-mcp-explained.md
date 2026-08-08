# Tools and MCP - What They Are (Full Explanation)

---

## What Is a Tool?

```
A TOOL = an ACTION the AI model can perform beyond just generating text.

Without tools: AI can only TALK (generate text responses)
With tools:    AI can DO THINGS (call APIs, search databases, run code)
```

---

## Simple Example

```
WITHOUT tools:
  You: "What's the weather in Dublin?"
  AI: "I don't have real-time data."

WITH tools:
  You: "What's the weather in Dublin?"
  AI thinks: "I have a tool called 'get_weather'. Let me use it."
  AI calls: get_weather(location="Dublin")
  Tool returns: {"temp": 15, "condition": "cloudy"}
  AI: "It's 15C and cloudy in Dublin right now."
```

---

## How It Actually Works (The Loop)

```
1. User asks: "Find all critical bugs in payments project"
2. You send to model: user question + list of available tools
3. Model decides: "I should use search_jira tool"
4. Model returns: {"tool_use": "search_jira", "params": {"query": "critical bug", "project": "PAYMENTS"}}
5. YOUR code: calls actual Jira API with those params
6. Jira returns: [{id: 123, title: "Login crash"}, {id: 456, title: "Payment timeout"}]
7. You send back to model: "here's the tool result: [...]"
8. Model: "I found 2 critical bugs: #123 Login crash and #456 Payment timeout"
9. User sees: the final answer

KEY: Model DOESN'T call Jira directly.
     Model tells YOUR CODE what to call. Your code executes. Returns result.
     Model = the brain. Tools = the hands. Your code = the middleman.
```

---

## What a Tool Definition Looks Like

```
You tell the model:
"You have access to these tools:"

Tool: search_jira
  Description: "Search Jira tickets"
  Parameters: {query: string, project: string}

Tool: get_database_record
  Description: "Fetch a record from the database"
  Parameters: {table: string, id: number}

Tool: create_ticket
  Description: "Create a new Jira ticket"
  Parameters: {title: string, description: string, priority: string}

Model reads these definitions and DECIDES when to use them.
```

---

## MCP (Model Context Protocol)

```
MCP = STANDARD for how AI connects to tools.

Without MCP: every AI tool has custom integration (messy, different per tool)
With MCP:    standard protocol. Any AI client → any MCP server → any tool.

MCP Server = something that PROVIDES tools to the AI:
├── jira-mcp-server: provides tools like search_tickets, create_ticket
├── github-mcp-server: provides tools like search_code, create_pr
├── database-mcp-server: provides tools like query, list_tables
└── Each server exposes tools in standard MCP format

Think of it like USB:
├── Before USB: every device had its own connector (messy)
├── After USB: one standard, everything plugs in
├── Before MCP: every AI tool integration was custom
├── After MCP: one standard, any tool plugs into any AI
```

---

## Enterprise Context (Your Platform Role)

```
AI + Tools = AI that can interact with your company's systems:
├── Search internal docs (Confluence, SharePoint)
├── Query databases (read customer data)
├── Create tickets (Jira, ServiceNow)
├── Run infrastructure commands (Terraform plan, kubectl)
├── Check monitoring (Datadog, CloudWatch metrics)
└── Call internal APIs (any microservice)

YOUR role as platform architect:
├── WHICH tools are available? (allow-list: only approved tools)
├── WHO can use which tools? (IAM: dev can search, only admin can create)
├── WHAT permissions does each tool have? (tool calls AS the user, not superuser)
├── HOW are tools hosted? (MCP servers on ECS/Lambda/AgentCore)
├── HOW is it audited? (every tool call logged: who, what, when)
└── HOW do you prevent abuse? (rate limits, approval for destructive actions)
```

---

## Can You Build Custom Tools?

```
BEDROCK: yes
├── Define any function as a tool in your API call
├── Model calls it → you execute → return result
└── Anything your code can do = can be a tool

KIRO: yes (via MCP servers)
├── Write an MCP server that exposes your tools
├── Connect it to Kiro
├── Now Kiro can use your custom tools
└── Examples: query CMDB, check deployment status, search wiki

ENTERPRISE PLATFORM:
├── Build MCP servers for internal systems
├── Host them on: ECS, Lambda, or AgentCore Gateway
├── Developers using Kiro → automatically get access
├── Governance: which tools, who can use, audit every call
└── YOUR JOB: build the platform that hosts and governs tools
```

---

## Interview One-Liner

> "A tool is a function the AI can call to interact with external systems. The model decides WHEN to use it and WHAT parameters to pass. Your code executes it. MCP standardizes how tools are exposed - like USB for AI integrations. My role: govern which tools exist, who can use them, and audit every invocation."
