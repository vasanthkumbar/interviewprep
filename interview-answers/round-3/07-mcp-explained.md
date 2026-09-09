# 07 — MCP (Model Context Protocol) Explained

> How AI models connect to external tools/data through a common standard. Know what MCP is,
> what an MCP server is, the client/server/protocol split, and the "before MCP" pain.

---

## WHAT MCP IS (the standard)

**MCP (Model Context Protocol)** = an open standard that lets AI models connect to external
tools and data through a **common, standardized interface**. A universal adapter between AI
assistants and real-world systems.

**The problem it solves:** before MCP, every AI-to-tool connection was custom-built. MCP
standardizes it — build one MCP server for your service, and *any* MCP-compatible AI can use it.

---

## THE THREE TERMS (don't conflate them)

| Term | What it is | Example |
|---|---|---|
| **MCP** | The protocol/standard (rules) — like USB or HTTP; a spec, not something you run | The spec itself |
| **MCP server** | A running program built to the standard, exposing an app's functions as tools | Kite MCP, GitHub MCP |
| **MCP client** | The AI app that connects to servers | Claude, another AI assistant |

```
MCP client (Claude)  ──speaks MCP──▶  MCP server (Kite)  ──▶  the actual service
   the AI                the protocol       the bridge program      Zerodha's systems
```

**Analogy:** MCP = the USB *standard* (a spec). MCP server = an actual USB *device* (printer,
mouse) built to that standard. MCP client = the laptop with USB ports.

---

## THE USB MENTAL MODEL

```
        ┌─────────────┐
        │   Claude    │   ← the laptop (MCP client)
        │  (has ports)│
        └──┬───┬───┬──┘
           │   │   │        ← MCP connections ("USB cables")
     ┌─────┘   │   └─────┐
     ▼         ▼         ▼
 ┌───────┐ ┌───────┐ ┌───────┐
 │ Kite  │ │GitHub │ │ Gmail │   ← MCP servers (the "devices")
 │ MCP   │ │ MCP   │ │ MCP   │
 └───────┘ └───────┘ └───────┘
  trading    code      email
```

---

## HOW THEY CONNECT (two things)

1. **Registration (config):** list each MCP server in the client's config — "here's Kite,
   here's GitHub, and how to reach each." (Plugging in the USB.)
2. **Authentication (your identity):** log into each service with your own credentials, so the
   AI acts *as you*, within *your* permissions. (Unlocking the device.)

After that, the client sees the **tools** each server advertises and calls the right one on
demand. You never name the tool — the AI matches your request to the tool from its description.

---

## EXAMPLE — CLAUDE + KITE / GITHUB / GMAIL

Each app builds an MCP server exposing chosen functions:
```
Kite MCP:    get_portfolio, get_quote, place_order
GitHub MCP:  list_pull_requests, create_issue, get_repo
Gmail MCP:   search_emails, send_email, draft_email
```

- "What's my portfolio worth?" → Claude calls Kite's `get_portfolio`.
- "Any open PRs?" → Claude calls GitHub's `list_pull_requests`.
- "Unread emails from my bank?" → Claude calls Gmail's `search_emails`.
- "Check if my portfolio dropped, and draft an email to my advisor" → Claude uses **Kite then
  Gmail** in one request (chaining multiple MCPs).

**"Zerodha Kite released an MCP"** = Zerodha built an MCP server exposing Kite's trading
functions as tools, so any MCP-compatible AI can query/act on your account in natural language.

---

## THE APP CONTROLS THE MENU (key point)

Each app decides **exactly which functions its MCP server exposes** — like a menu the app
writes. The client can only use what's on the menu.

```
Kite MCP menu (written by Zerodha):
  ✅ get_portfolio   ✅ get_quote   ✅ place_order
  ❌ transfer_funds  ❌ close_account   ← not exposed → AI cannot do these
```

Two conditions for a function to work: **(1) the app exposed it AND (2) your authenticated
account has permission for it.** This is a deliberate security/control feature.

---

## WITHOUT MCP — THE M×N EXPLOSION

Before MCP, every AI + every tool needed a custom integration:
```
3 AIs × 3 tools = 9 custom integrations (M×N)
Add a tool → rebuild for every AI. Repeated, fragile, unreusable.
```

With MCP — build to the standard once:
```
Each tool builds 1 MCP server; each AI supports MCP once = M+N
Add a tool → build one MCP server → every AI can use it instantly.
```

Exactly like **USB replaced device-specific ports.**

---

## SECURITY NOTES (esp. for finance/infra MCPs)

- **Authentication still applies** — you authenticate as yourself; the AI acts within your
  permissions, doesn't bypass security.
- **Read-only vs action-taking tools** — reading a portfolio is low-risk; *placing trades* or
  *changing infra* needs strong guardrails/confirmations.
- **Prompt injection / hallucination become real-money/real-infra risks** when tools take
  actions. Guardrails matter.

Ties to the "Kiro bootstrap" pattern: an **MCP server is the bridge between an AI and a
system**, and the **user authenticates with their own identity** (e.g., AWS MCP server + SSO).

---

## CRISP INTERVIEW LINE

> "MCP is an open standard — like USB or HTTP — that lets AI models connect to external tools
> through a common interface. An MCP server is an actual program built to that standard,
> exposing a specific app's functions as tools; the MCP client is the AI, like Claude. You
> connect by registering the server in the client's config and authenticating with your own
> identity, then the AI can call exactly the functions the app chose to expose — a menu the app
> writes. Before MCP, every AI-to-tool pair needed a custom integration — an M×N explosion; MCP
> makes it build-once-use-everywhere, M+N. The catch is security: you act within your own
> permissions, and any tool that takes actions needs serious guardrails."

---

## ONE-LINE TAKEAWAY

**MCP = the standard (rules). MCP server = a running bridge exposing an app's chosen functions
as tools. MCP client = the AI (Claude). Connect via config + your own auth; the AI calls exactly
the exposed functions. Replaces M×N custom integrations with M+N — like USB for AI-to-tool
connections.**
