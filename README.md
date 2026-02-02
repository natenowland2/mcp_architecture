# MCP Server Architecture: Organizational Brain Platform

## Overview
This document outlines the proposed architecture for an MCP (Model Context Protocol) Server powering the "Organizational Brain" platform. This platform ingests business knowledge and represents it as Persistent Memory Nodes (PMNs), enabling rich interactions via chat and 3D semantic visualization.

---

## 1. MCP Server Setup

- **Framework**: Python SDK with `FastMCP`
- **Initialization**:
  ```python
  mcp = FastMCP("Organizational Brain")
  ```
- **Lifecycle Management**:
  Use `lifespan` context to load DB/vector store connections and cache PMNs.

---

## 2. Resources: Persistent Memory Nodes (PMNs)

Expose business knowledge as MCP `Resources`:

- **URI Format**: `pmn://{node_id}`
- **Example**:
  ```python
  @mcp.resource("pmn://{node_id}")
  async def get_pmn(node_id: str, ctx: Context) -> str:
      return await ctx.request_context.lifespan_context.db.load_pmn(node_id)
  ```

Include:
- Metadata (tags, source, author)
- Canonization status (filter if not approved)

---

## 3. Prompts: Onboarding & Canonization

Model multi-stage onboarding using reusable prompts:

```python
@mcp.prompt()
def gather_mission_statement() -> list[Message]:
    return [
        UserMessage("What's your company mission?"),
        AssistantMessage("Please describe your core mission in 1–2 sentences.")
    ]
```

- Gating logic enforced via DB state
- Prompts can build structured memory nodes from answers

---

## 4. Tools: External Integrations

Wrap external APIs as MCP `Tools`:

### Examples
```python
@mcp.tool()
async def export_to_notion(content: str, ctx: Context) -> str:
    notion_token = ctx.auth.get_token("notion")
    return await push_to_notion(content, notion_token)
```

- Slack, Google Docs, Notion export
- Use OAuth with `auth_provider`
- Return confirmation or deep links

---

## 5. Context Filtering: Canonization Gate

Resources and prompts check canonization status. Only approved PMNs are visible to the Domain Language Model (DLM).

- Store canonization state in DB
- Apply filter in resource loader

---

## 6. Transports

- **Development**: `mcp dev server.py`
- **Production**: Streamable HTTP transport
  - With session management for agents (Claude, Postman)
  - Optional: Starlette or FastAPI mount

---

## 7. Constellation View: Semantic Graph

Expose data for 3D visualization:

```python
@mcp.resource("constellation://map")
def get_network_graph() -> dict:
    return generate_graph_from_pmn_relationships()
```

- Frontend: Three.js or React-Force-Graph
- Clicking node fetches `pmn://{id}`

---

## 8. Governance Tools

Provide review and approval capabilities:

- **Tool**: `approve_pmn(node_id: str)`
- **Review Resource**:
  ```python
  @mcp.resource("review://pending")
  def list_pending_reviews():
      return fetch_noncanon_pmns()
  ```

Only canonized resources are exposed to end users and AI interfaces.

---

## Summary

| Component          | MCP Primitive | Implementation                    |
|-------------------|---------------|-----------------------------------|
| PMNs              | Resource      | `pmn://{node_id}`                |
| Onboarding        | Prompt        | `@mcp.prompt()` templates        |
| External Actions  | Tool          | Notion, Slack, GDocs integrations |
| Visualization     | Resource      | `constellation://map`            |
| Governance        | Tool + Resource | Canonization tools               |
| Chat UI (Starling)| MCP Client    | Reads approved PMNs              |

The MCP server becomes the canonical memory interface between user data, external tools, and the chat interface.

