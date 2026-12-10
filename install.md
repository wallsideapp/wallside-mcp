# Install the Wallside Remote MCP Server

This guide configures the public, read-only **Wallside** (Simplified Chinese: **尺幅**) remote Model Context Protocol (MCP) server.

- **Endpoint**: `https://thewallside.com/mcp`
- **Transport**: Stateless Streamable HTTP (`POST` JSON-RPC 2.0)
- **Protocol versions**: `2026-07-28`, `2025-11-25`
- **Server card**: `https://thewallside.com/.well-known/mcp.json`
- **Authentication**: None required (no API key, OAuth flow, or account)
- **Setup type**: Declarative configuration only — do not download or execute remote shell scripts.

## Instructions for AI Agents

1. Detect which MCP client or configuration file manages this environment.
2. Add a single remote Streamable HTTP server entry named `wallside` pointing to `https://thewallside.com/mcp`. Do not overwrite unrelated existing servers.
3. If you cannot edit the user's client configuration (for example, inside a hosted web or mobile app), reply with the exact manual steps for that client from the table below.
4. Once loaded (ask the user to reload MCP servers or start a new session if hot-reload is not automatic), verify the connection by calling `search_artworks` with `{"query": "Monet", "limit": 1}` and presenting the title, artist, museum credit, license link, and canonical artwork URL.

## Client Configurations

### Codex CLI

Run:

```sh
codex mcp add wallside --url https://thewallside.com/mcp
```

Or append to `~/.codex/config.toml` (or `.codex/config.toml` inside a trusted project):

```toml
[mcp_servers.wallside]
url = "https://thewallside.com/mcp"
```

### Claude Code

```sh
claude mcp add --transport http wallside https://thewallside.com/mcp
```

### Antigravity

Merge into `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "wallside": {
      "url": "https://thewallside.com/mcp"
    }
  }
}
```

### Cursor, Gemini CLI, and Other JSON MCP Clients

Merge the same server object into your client's `mcpServers` map (or HTTP server array where required by that client):

```json
{
  "mcpServers": {
    "wallside": {
      "url": "https://thewallside.com/mcp"
    }
  }
}
```

### Hosted Web & Desktop Apps (Manual Setup)

- **Grok**: Open `https://grok.com/connectors` (requires an eligible paid plan; Business/Enterprise teams may need admin approval) → **Add a custom connector** → enter name `Wallside` and URL `https://thewallside.com/mcp` → save with no credentials.
- **Claude (claude.ai / Desktop / Mobile)**: **Settings → Connectors → Add custom connector** → enter `https://thewallside.com/mcp` → leave OAuth/credentials empty → save.
- **ChatGPT & other connector-enabled apps**: Open the app's custom MCP connector settings → add a remote Streamable HTTP connector pointing to `https://thewallside.com/mcp` with no authentication.

## Available Read-Only Tools

- `search_artworks` — Search 10,000+ public-domain museum paintings by title, artist, museum, mood, `aspect`, `tone`, `brightness`, OKLab `wallHex` harmony, minimum printable cm at 180/240/300 DPI, or `curation` (`all`, `home`, `hidden-gems`) across 10 languages.
- `curate_wall_set` — Solve a cohesive `pair`, `triptych`, or `grid4` multi-frame gallery set using aspect-ratio spread, pairwise OKLab palette Chamfer distance, optional `wallHex` harmony, automatic ~67% span frame sizing, and numbered hanging hook coordinates.
- `search_tv_art` — Browse landscape paintings curated for 4K 16:9 Frame TVs by theme or keyword.
- `get_artwork` — Fetch live metadata, max print cm at 300/240/180 DPI, museum credit, canonical page link (`url`), and room-prefilled framing deep link (`framingToolUrl`, supporting `wallHex`, `frame`, `mat`, `matColor`, `weighted`) by canonical `slug`.
- `get_today_artwork` — Fetch today's featured curated painting (`Asia/Shanghai` calendar day).
- `calculate_framing_spec` — Calculate custom framing shop cut dimensions in `mm`, `cm`, or `in`.
- `match_wall_palette` — Match a 6-digit hex wall color or preset swatch to frame finish, mat board, artwork direction, and glazing.
- `plan_gallery_wall` — Lay out six multi-frame arrangements above furniture or on an open wall with numbered hook coordinates.
- `calculate_print_size` — Convert pixels to 300/240/180 DPI print sizes, or compute 300 DPI targets for ISO, US, IKEA, and Japanese frames.

## Optional Usage Skill

For best tool chaining, quota efficiency, and attribution formatting, also read `https://thewallside.com/mcp/SKILL.md`.

## Attribution, Safety, and Fair Use

- Credit the artist, year, museum `creditLine`, and `license` in plain text, and link users to the canonical `url` on `thewallside.com` (for viewing, full provenance/license links, and downloading) plus `framingToolUrl` for framing previews. Only surface inline `sourceUrl` / `licenseUrl` links when returned by the tool for attribution-link licenses (such as `CC BY`). Do not present raw CDN `imageUrl` links as download buttons.
- Search results omit sensitive historical imagery by default; `get_artwork` withholds direct image URLs for flagged works.
- Repeated semantic searches are cached at the edge for 60 minutes. If a response includes `semanticLimited: true`, inform the user briefly and retry with artist, title, or museum keywords.
