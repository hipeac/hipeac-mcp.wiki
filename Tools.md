The server exposes the following MCP tools. All tools are read-only.

## Members

### `get_metadata`

**Retrieve structured metadata.**
This is the **discovery tool**. Call this first to get IDs for topics, application areas, institution types, employment types, and career levels. These IDs are required for filtering in other tools.

> **Typical agent workflow**: Call `get_metadata` once to discover valid IDs, then use those IDs as filter parameters in `search_members`, `search_jobs`, or other tools. The tool descriptions already guide agents through this pattern.

### `search_members`

**Search network members with filters.**
Find researchers and industry experts in the HiPEAC network.

- **Inputs**:
  - `query`: Text search (name, email) — not for research topics or areas.
  - `topic_ids`: List of research topic IDs (from `get_metadata`).
  - `application_area_ids`: List of application area IDs.
  - `countries`: ISO country codes.
  - `institution_type_ids`: Institution type IDs.
  - `membership_types`: Filter by membership status.
  - `limit`: Max results (default: 50, max: 100).

## Jobs

### `search_jobs`

**Search open positions at HiPEAC member institutions.**
Returns job summaries with a truncated description preview — use `get_job` for the full text.

- **Inputs**:
  - `query`: Text search (job title, description, location, institution name).
  - `topic_ids`: List of research topic IDs (from `get_metadata`).
  - `application_area_ids`: List of application area IDs.
  - `employment_type_id`: Employment type ID (from `get_metadata`).
  - `career_level_ids`: List of career level IDs (from `get_metadata`).
  - `countries`: ISO country codes.
  - `include_expired`: Include jobs past their application deadline (default: false).
  - `limit`: Max results (default: 20, max: 50).

### `get_job`

**Retrieve one job posting with its full description.**

- **Inputs**:
  - `job_id`: Job ID from a `search_jobs` result.

## Events

### `list_events`

**List available HiPEAC events.**
Returns conferences and ACACES summer schools with their IDs, names, dates, and locations. Call this first to get valid event IDs for `search_in_event`.

- **Inputs**:
  - `event_type`: `'conference'` or `'acaces'`. Omit for both.
  - `year`: Filter to events starting in this year.
  - `limit`: Max results (default: 20, max: 50).

### `search_in_event`

**Search within one HiPEAC event using semantic search** — not across multiple events.
Searches everything indexed for a single event: its overview/schedule and its individual activities (keynotes, courses, workshops). Returns ranked results with summaries, speakers or organizers, and content previews.

> **IMPORTANT**: Call `list_events` first to retrieve a valid event ID.

- **Inputs**:
  - `query`: Primary keyword-rich search query optimized for semantic similarity.
  - `queries`: Up to 2 additional query variants for multi-angle search.
  - `event_id`: Event ID from `list_events` (defaults to the latest conference).
  - `limit`: Max results (default: 5, max: 10).

## Vision

### `search_vision`

**Search HiPEAC Vision strategic documents.**
Semantic search over HiPEAC Vision documents — describe what you're looking for in plain language and get back the most relevant articles, ranked by relevance. If no year is specified, the tool resolves the latest published Vision edition from the database and searches that edition. Explicit `year` or `years` parameters can target draft editions too.

- **Inputs**:
  - `query`: Natural language query (keyword-rich, optimized for semantic similarity).
  - `queries`: Up to 2 additional query variants for multi-angle search.
  - `year`: Specific year to search (e.g., 2026).
  - `years`: List of years to search and compare.

Each result includes a `resource_uri` of the form `hipeac://vision/{year}/{slug}`. Clients with resource support should read the full article via that URI. See [[Resources]] for details and fallback tools.

> **Draft editions**: If a requested year is draft, results include `is_draft: true`. Clients should explicitly say that draft content may change.
>
> **Weak matches**: If nothing scores above the confident-match threshold, the tool returns lower-confidence results anyway (flagged `is_fallback: true`) rather than nothing, so the model has something to reason from.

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
