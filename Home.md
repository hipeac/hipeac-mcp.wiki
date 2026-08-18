This MCP server provides intelligent search and discovery tools for the HiPEAC research network.

## Features

### Tools

- **get_metadata**: Discovery tool — returns valid IDs for topics, application areas, institution types, employment types, and career levels.
- **search_members**: Find experts by topic, country, or institution.
- **search_jobs → get_job**: Browse open positions at HiPEAC member institutions, then fetch full details for one.
- **get_events → search_event**: List conferences and summer schools, then search activities within one.
- **search_vision → get_vision_article**: Semantic search across HiPEAC Vision editions, then fetch a full article.

Each `→` pair reflects the required call order: the first tool discovers valid IDs or candidates, the second fetches full detail using an ID from the first. See [[Tools]] for the complete reference.

## Design Philosophy

This MCP server focuses on **intelligence and synthesis** rather than CRUD operations:

- ✅ Search and discover members by research interests
- ✅ Find collaborators with complementary expertise
- ✅ Analyze network structure and research communities
- ❌ Create/update/delete member records (use the web API for that)

The goal is to provide value that goes beyond what the REST API offers: contextual recommendations, multi-dimensional searches, and intelligent matchmaking.

## Architecture

- **Read-only** — this server can only read HiPEAC data, never write to it, enforced at multiple independent levels so a bug can't turn a read into a write.
- **Self-contained** — no runtime dependency on the main `hipeac` project; it connects directly to the database.

## Pages

- [[Integrations]] — Claude.ai, Mistral Vibe, ChatGPT, VS Code, and other clients
- [[Tools]] — Detailed tool reference
- [[Resources]] — MCP resources
