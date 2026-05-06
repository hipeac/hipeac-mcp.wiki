The server exposes the following MCP tools. All tools are read-only.

## Members

### `get_metadata`

**Retrieve structured metadata.**
This is the **discovery tool**. Call this first to get IDs for topics, application areas, and institution types. These IDs are required for filtering in other tools.

> **Typical agent workflow**: Call `get_metadata` once to discover valid IDs, then use those IDs as filter parameters in `search_members` or other tools. The tool descriptions already guide agents through this pattern.

### `search_members`

**Search network members with filters.**
Find researchers and industry experts in the HiPEAC network.

- **Inputs**:
  - `query`: Text search (name, email, institution).
  - `topic_ids`: List of research topic IDs (from `get_metadata`).
  - `application_area_ids`: List of application area IDs.
  - `countries`: ISO country codes.
  - `institution_type_ids`: Institution IDs.
  - `membership_types`: Filter by membership status.

## Publications

### `search_publications`

**Search publications across the HiPEAC network.**
Find research output by keyword across all member publications. Returns matching papers with abstracts, keywords, TLDR summaries (from Semantic Scholar when available), and — crucially — `hipeac_members`: the usernames of HiPEAC members who authored each paper.

- **Inputs**:
  - `query`: Keywords to search in titles, abstracts, and keywords.
  - `year`: Optional year filter.
  - `limit`: Max results (default: 20, max: 100).

- **Enrichment sources**: Publications may be enriched from **OpenAlex** (abstracts, author-specified keywords) and/or **Semantic Scholar** (ML-classified fields of study, TLDR summaries, citation counts). The `enrichment_sources` field lists which sources contributed data.

> **Agent workflow**: Use `search_publications` to find who works on a topic, then `search_members` for their full profiles, or `search_vision` to compare with strategic priorities.

### `search_member_publications`

**Get a specific member's publications.**
Retrieve all publications for a member, optionally filtered by keyword or year.

- **Inputs**:
  - `username`: The member's username (e.g., `"kdbosche"`).
  - `query`: Optional keyword filter on titles/abstracts/keywords.
  - `year`: Optional year filter.
  - `limit`: Max results (default: 20, max: 100).

> **Agent workflow**: Use `search_member_publications` to understand a member's research, then `search_vision` to assess alignment with HiPEAC strategic themes.

## Events

### `get_events`

**List available HiPEAC events.**
Returns conferences and ACACES summer schools with their IDs, names, dates, and locations. Call this first to get valid event IDs for `search_event`.

- **Inputs**: none.

### `search_event`

**Search activities within a HiPEAC event using semantic search.**
Returns ranked sessions, workshops, tutorials, and other activities with summaries, speakers or organizers, and content previews.

> **IMPORTANT**: Call `get_events` first to retrieve valid event IDs.

- **Inputs**:
  - `query`: Primary keyword-rich search query optimized for semantic similarity.
  - `queries`: Up to 2 additional query variants for multi-angle search.
  - `event_id`: Event ID from `get_events` (defaults to the latest conference).
  - `limit`: Max results (default: 5, max: 10).

## Vision

### `search_vision`

**Search HiPEAC Vision strategic documents.**
FAISS-backed RAG semantic search over HiPEAC Vision documents. The tool embeds queries, retrieves the most relevant indexed chunks from the Vision vector indexes, and returns ranked article-level results. If no year is specified, the tool resolves the latest published Vision edition from the database and searches that edition. Explicit `year` or `years` parameters can target draft editions too.

- **Inputs**:
  - `query`: Natural language query (keyword-rich, optimized for semantic similarity).
  - `queries`: Up to 2 additional query variants for multi-angle search.
  - `year`: Specific year to search (e.g., 2025).
  - `years`: List of years to search and compare.
  - `limit`: Max results (default: 4, max: 5).

Each result includes a `resource_uri` of the form `hipeac://vision/{year}/{slug}`. Clients with resource support should read the full article via that URI. See [[Resources]] for details and fallback tools.

> **Implementation note**: This tool uses retrieval only (FAISS vector search over indexed Vision chunks). It does not use an LLM generation step inside the tool itself.
>
> **Draft editions**: If a requested year is draft, results include `is_draft: true`. Clients should explicitly say that draft content may change.

### `get_vision_overview`

**Fallback tool** — prefer the [`hipeac://vision/{year}`](Resources#hipeacvisionyear) resource when your client supports MCP resources.

Retrieves the table of contents and download links for a HiPEAC Vision year.

- **Inputs**:
  - `year`: Vision year. If omitted, the tool uses the latest published edition.

### `get_vision_article`

**Fallback tool** — prefer the [`hipeac://vision/{year}/{slug}`](Resources#hipeacvisionyearslug) resource when your client supports MCP resources.

Retrieves the full markdown content of a HiPEAC Vision article. Use after `search_vision` when the `content_preview` alone cannot answer the question.

- **Inputs**:
  - `slug`: Article slug from a `search_vision` result.
  - `year`: Vision year. If omitted, the tool uses the latest published edition.

When the requested edition is draft, the returned markdown includes an explicit draft notice.
