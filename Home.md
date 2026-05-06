This MCP server provides intelligent search and discovery tools for the HiPEAC research network.

## Features

### Tools

- **get_metadata**: Discovery tool — returns valid IDs for topics, application areas, and institution types.
- **search_members**: Find experts by topic, country, or institution.
- **search_publications** / **search_member_publications**: Search research output across the network.
- **get_events** / **search_event**: Browse conferences and search event activities.
- **search_vision**: Semantic search in the latest published HiPEAC Vision edition by default, or explicitly requested draft/past editions.

## Design Philosophy

This MCP server focuses on **intelligence and synthesis** rather than CRUD operations:

- ✅ Search and discover members by research interests
- ✅ Find collaborators with complementary expertise
- ✅ Analyze network structure and research communities
- ❌ Create/update/delete member records (use the web API for that)

The goal is to provide value that goes beyond what the REST API offers: contextual recommendations, multi-dimensional searches, and intelligent matchmaking.

## Architecture

- **Django ORM** for type-safe, composable database queries (read-only mode)
- **Embedded models** — minimal model definitions mirroring main `hipeac` data structures
- **Self-contained** — no runtime dependency on `hipeac` project
- **Multi-layer write protection** — database, router, and model-level safeguards

## Pages

- [[Integrations]] — Claude.ai, Mistral Le Chat, ChatGPT, VS Code, and other clients
- [[Tools]] — Detailed tool reference
- [[Resources]] — MCP resources
