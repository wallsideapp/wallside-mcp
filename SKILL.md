---
name: wallside
description: Use the read-only Wallside (尺幅) MCP server to discover public-domain museum paintings by mood, color, or artist, find 4K 16:9 Frame TV art, and compute custom picture-framing dimensions, wall color pairings, print DPI targets, and gallery-wall hook coordinates.
---

# Wallside Art Curation & Framing Skill

Use this workflow when the `wallside` remote MCP server (`https://thewallside.com/mcp`) is connected. If it is not configured yet, follow `https://thewallside.com/mcp/install.md`.

## Recommended Tool Workflow

1. **Match the room first (when the user gives a wall color or swatch)**:
   - Call `match_wall_palette` with a 6-digit `hex` (e.g. `#E9E5DA`) or a named `preset` (`plaster`, `linen`, `sage`, `clay`, `concrete`, `limestone`, `oak`, `navy`) to select frame finish, mat board color, artwork direction, and glazing.
2. **Search efficiently (avoid redundant fan-out)**:
   - Prefer **1–2 focused calls** to `search_artworks` with `limit: 8`–`12` instead of firing many near-synonym queries in parallel.
   - Set `lang` to match the user's language (`en`, `zh-Hans`, `zh-Hant`, `ja`, `ko`, `de`, `fr`, `es`, `pt-BR`, `it`). Use Simplified Chinese brand name **尺幅** when writing in `zh-Hans`, and **Wallside** otherwise.
   - Use `aspect` (`landscape`, `portrait`, `square`), `tone` (`warm`, `cool`, `neutral`), and `brightness` (`bright`, `mid`, `dark`) when the user specifies orientation or room mood.
   - For Samsung The Frame, Hisense CanvasTV, or Apple TV 16:9 displays, call `search_tv_art` directly instead of `search_artworks`.
   - For a daily curated pick with editorial framing notes, call `get_today_artwork`.
3. **Inspect chosen works live**:
   - Once you narrow down to 1–3 candidates, call `get_artwork` with each `slug` for full medium, original dimensions, attribution, and framing studio link (`framingToolUrl`).
4. **Add actionable measurements (when room, frame, or pixel specs are mentioned)**:
   - Multi-frame layout above a sofa, bed, console, or open wall → `plan_gallery_wall` (share the returned pre-filled `url` so the user can view and print the diagram).
   - Local frame-shop cut dimensions → `calculate_framing_spec` (`width`, `height`, `unit`, `style`, optional `border`, `layout`, `lip`, `overlap`).
   - Print resolution checks or standard frame pixel targets (ISO, US, IKEA, Japanese) → `calculate_print_size`.

## Output & Safety Rules

- **Preserve attribution**: Always include the artist, year (when available), museum `creditLine`, `sourceUrl`, `licenseUrl`, and the canonical `url` on `thewallside.com` for every recommended artwork.
- **Keep links clickable**: Surface `framingToolUrl` when the user wants to test mats/frames visually on the selected painting.
- **Respect content ratings**: Never fabricate or guess image URLs for sensitive items where `get_artwork` sets `sensitive: true` and omits `imageUrl`; direct the user to the canonical artwork page URL instead.
- **Handle rate/budget limits gracefully**: If `search_artworks` returns `semanticLimited: true`, mention the temporary busy/daily semantic limit concisely and follow up with exact artist, title, or museum keywords (which run against cached lexical lookup).
- **Use unit consistency**: Echo physical measurements clearly in the user's preferred unit (`cm`, `mm`, or `in`) and distinguish outer frame dimensions from mat window opening and paper size.
