MCP Resources provide direct access to static or semi-static content via URI. Clients that support the MCP resources protocol should prefer these over the equivalent fallback tools.

## Vision

### `hipeac://vision/{year}`

**Table of contents and download links for a HiPEAC Vision year.**
Returns a JSON document listing all sections and articles (title, slug, summary, resource URI, URL) plus PDF and EPUB download links. The JSON also includes an `is_draft` flag for the requested edition. Use this when the user asks what topics the Vision covers, requests a full article list, or needs the document download URL.

- `year`: Vision year (e.g. `2025`).

**Fallback tool for clients without resource support:** [`get_vision_overview`](Tools#get_vision_overview)

### `hipeac://vision/{year}/{slug}`

**Full markdown content of a HiPEAC Vision article.**
Use this when a comprehensive answer requires the complete article text — for example to enumerate all recommendations or extract detailed technical content. The `resource_uri` field in [`search_vision`](Tools#search_vision) results maps directly to this URI. When the requested edition is draft, the markdown includes an explicit draft notice.

- `year`: Vision year (e.g. `2025`).
- `slug`: Article slug from a `search_vision` result.

**Fallback tool for clients without resource support:** [`get_vision_article`](Tools#get_vision_article)
