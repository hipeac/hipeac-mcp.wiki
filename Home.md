This MCP server provides intelligent search and discovery tools for the HiPEAC research network.

## Features

### Tools

- **get_metadata**: Discovery tool — returns valid IDs for topics, application areas, institution types, employment types, and career levels.
- **search_members**: Find experts by topic, country, or institution.
- **search_jobs** / **get_job**: Browse open positions at HiPEAC member institutions.
- **get_events** / **search_event**: Browse conferences and summer schools, and search event activities.
- **search_vision**: Semantic search in the latest published HiPEAC Vision edition by default, or explicitly requested draft/past editions.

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

- [[Integrations]] — Claude.ai, Mistral Le Chat, ChatGPT, VS Code, and other clients
- [[Tools]] — Detailed tool reference
- [[Resources]] — MCP resources
