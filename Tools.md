## `get_metadata`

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

### `search_vision`

**Search HiPEAC Vision strategic documents.**
Semantic search over the HiPEAC Vision reports (2025, 2026). Good for finding strategic insights, trends, and recommendations.

- **Inputs**:
  - `query`: Natural language query.
  - `year`: Specific year to search (e.g., 2025).
  - `years`: List of years to compare.
