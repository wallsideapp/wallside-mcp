# Wallside MCP

Official documentation, agent install instructions, and optional usage skill for the public, read-only **Wallside** (简体中文：**尺幅**) remote Model Context Protocol (MCP) server.

Connect 10,000+ public-domain museum paintings and deterministic picture-framing calculators to any MCP-compatible AI agent — free, stateless, with no account or API key.

- **Setup guide**: https://thewallside.com/tools/mcp/ (中文：https://thewallside.com/zh-Hans/tools/mcp/)
- **MCP endpoint**: `https://thewallside.com/mcp`
- **Agent install doc**: https://thewallside.com/mcp/install.md ([local mirror](./install.md))
- **Agent skill**: https://thewallside.com/mcp/SKILL.md ([local mirror](./SKILL.md))
- **Server card**: https://thewallside.com/.well-known/mcp.json ([snapshot](./server-card.json))
- **Transport**: Stateless Streamable HTTP (`POST` JSON-RPC 2.0) · MCP `2026-07-28` & `2025-11-25`

---

## Install via Your AI Agent (Recommended)

Paste this prompt into **Antigravity, Codex, Claude Code, Cursor, Gemini CLI**, or any agent with web access:

```text
Read https://thewallside.com/mcp/install.md and add the Wallside read-only MCP server (https://thewallside.com/mcp) to this client, then verify by searching for one Monet painting.
```

Declarative configuration only — no remote shell scripts, local binaries, or API keys.

---

## Manual Setup

### Web & App Connectors (Grok, Claude, ChatGPT)

Add a custom remote Streamable HTTP connector with URL `https://thewallside.com/mcp` and leave OAuth / API key fields empty:

- **Grok**: https://grok.com/connectors (eligible paid plan; Business/Enterprise teams may require admin approval) → **Add a custom connector**
- **Claude** (claude.ai / Desktop / Mobile): **Settings → Connectors → Add custom connector**
- **ChatGPT & other MCP apps**: Custom remote MCP connector settings

### CLI

**Codex CLI**

```sh
codex mcp add wallside --url https://thewallside.com/mcp
```

**Claude Code**

```sh
claude mcp add --transport http wallside https://thewallside.com/mcp
```

### Config File

**JSON** (`mcpServers` — Antigravity `~/.gemini/config/mcp_config.json`, Cursor, Gemini CLI, etc.)

```json
{
  "mcpServers": {
    "wallside": {
      "url": "https://thewallside.com/mcp"
    }
  }
}
```

**TOML** (Codex `~/.codex/config.toml`)

```toml
[mcp_servers.wallside]
url = "https://thewallside.com/mcp"
```

---

## Example Prompts

- **Multi-frame gallery wall curation**: *"Curate a balanced triptych of quiet Nordic misty landscapes above my 220 cm sofa against a #C6C1B9 wall using hidden-gems curation, with hanging hook coordinates."*
- **OKLab color + 300 DPI hard constraints**: *"Find 6 hidden-gem horizontal paintings matching a #9BA992 sage wall that can print at least 30 cm wide at 300 DPI."*
- **Room photo mockup**: *(Attach a photo of your wall)* *"Sample my wall color, match a walnut or oak frame finish, recommend 3 calm horizontal museum paintings for above this piano, and preview the top pick framed on my wall."*
- **Room styling & gallery wall**: *"My living room wall is #E9E5DA and my sofa is 220 cm wide. Recommend a frame finish, find 4 warm horizontal museum landscapes, and calculate triptych hanging hook coordinates."*
- **Artist lookup & shop spec sheet**: *"Find four Monet paintings, inspect the museum credit and license for the first one, and calculate a weighted-bottom framing spec sheet for a 40 × 50 cm print."*
- **4K Frame TV art**: *"Suggest 5 horizontal flower paintings suited for a 4K 16:9 Frame TV, with titles, artists, aspect ratios, and links to download."*

---

## Available Read-Only Tools (9)

In hosts that support **MCP Apps (SEP-1865)**, all six visual tools (`search_artworks`, `search_tv_art`, `get_artwork`, `get_today_artwork`, `curate_wall_set`, and `plan_gallery_wall`) attach `ui://wallside/gallery-preview.html` (`text/html;profile=mcp-app`) for inline interactive previewing with real solid-wood 9-slice frame textures, wall color swatches, mat border toggles (`weighted` / `even` / `none`), furniture-scale multi-frame elevations, hanging hook overlays, and live `calculate_framing_spec` / `curate_wall_set` calls — sandboxed with strict CSP (`connectDomains: []`).

| Tool | Category | Description | Web Version |
| :--- | :--- | :--- | :--- |
| `search_artworks` | Artwork | Search 10,000+ public-domain paintings by keyword, mood, `aspect`, `tone`, `brightness`, D65 OKLab `wallHex` harmony, minimum print cm (`180`/`240`/`300` DPI), or `curation` (`all`, `home`, `hidden-gems`) in 10 languages. | [Browse](https://thewallside.com/artworks/all/) |
| `curate_wall_set` | Artwork | Solve a coherent `pair`, `triptych`, or `grid4` gallery wall via combinatorial scoring over aspect-ratio spread, pairwise OKLab palette Chamfer distance, optional `wallHex` harmony, style/medium/era coherence, and artist diversity, with ~67% span frame sizing and numbered hook coordinates. | [Planner](https://thewallside.com/tools/gallery-wall-planner/) |
| `search_tv_art` | Artwork | Browse landscape museum paintings curated for 4K 16:9 art TVs by theme or keyword (optional `wallHex` pre-fill). | [Frame TV](https://thewallside.com/tv-art/) |
| `get_artwork` | Artwork | Fetch live metadata, dimensions, `maxPrintCm` at 300/240/180 DPI, museum credit, canonical page link, and room-prefilled framing deep link (`wallHex`, `frame`, `mat`, `matColor`, `weighted`) by `slug`. | [Artworks](https://thewallside.com/artworks/) |
| `get_today_artwork` | Artwork | Return today's featured painting (`Asia/Shanghai` calendar day) with editorial and framing notes. | [Today](https://thewallside.com/today/) |
| `calculate_framing_spec` | Framing | Compute outer frame, rebate seat, mat cutout opening, visible artwork, and backing dimensions (`mm`, `cm`, `in`). | [Spec Sheet](https://thewallside.com/tools/framing-spec-sheet/) |
| `match_wall_palette` | Framing | Match a 6-digit hex wall color or preset swatch to frame finish, mat board, artwork direction, and glazing via OKLab. | [Color Matcher](https://thewallside.com/tools/wall-color-matcher/) |
| `plan_gallery_wall` | Framing | Lay out six multi-frame arrangements above furniture or on an open wall with numbered hook coordinates. | [Planner](https://thewallside.com/tools/gallery-wall-planner/) |
| `calculate_print_size` | Framing | Convert pixel dimensions to 300/240/180 DPI print sizes, or get 300 DPI targets for ISO, US, IKEA, and Japanese frames. | [DPI Calc](https://thewallside.com/tools/print-size-calculator/) |

The four framing calculators share the same pure math modules exposed directly in the browser via progressive WebMCP (`document.modelContext`).

---

## Attribution, Safety & Fair Use

- Every artwork includes plain-text museum attribution (`creditLine`), license label, and its canonical link on `thewallside.com` (for viewing, full provenance/license links, and downloading). Inline `sourceUrl` and `licenseUrl` fields are returned only when required by license (such as `CC BY`). Please keep user-facing viewing and download links pointed to `thewallside.com`.
- Search tools exclude sensitive historical imagery by default; `get_artwork` omits direct image URLs for flagged items and links to the website warning page instead.
- This is a free, shared public service with edge rate limiting and 60-minute semantic search caching. Repeated or high-volume bursts fall back gracefully to cached lexical matching (`semanticLimited: true`).
- The server is hosted directly on Cloudflare Workers (`thewallside.com`); this repository tracks the public contract, install instructions, skill guide, and issue tracker (`support@thewallside.com`).

## License

Documentation and contract files in this repository are licensed under the [MIT License](./LICENSE). Individual museum artworks remain subject to their respective public-domain dedications or open-access licenses documented on each canonical page on `thewallside.com`.
