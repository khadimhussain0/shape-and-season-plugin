# Shape & Season plugin

Seasonal color analysis and face-shape guides for AI assistants: connect Claude Code, Cursor, Codex or any MCP client to [Shape & Season](https://shapeandseason.com).

This repo holds only the connection files. The server runs at `https://mcp.shapeandseason.com/mcp`.

## Install

**Claude Code**

```
/plugin marketplace add khadimhussain0/shape-and-season-plugin
/plugin install shape-and-season@shape-and-season
```

**Cursor (Grok Build)**: add to `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "shape-and-season": { "url": "https://mcp.shapeandseason.com/mcp" }
  }
}
```

**Codex**

```
codex mcp add shape-and-season --url https://mcp.shapeandseason.com/mcp
```

**Any other MCP client**: add a remote (streamable HTTP) server with the URL `https://mcp.shapeandseason.com/mcp`. No key, no sign-in.

## What it can do

| Tool | What it answers |
| --- | --- |
| `get_season_palette` | A season's colors with hex codes, neutrals, metals and colors to avoid |
| `find_my_season` | The two closest seasons for a described undertone, depth and intensity |
| `compare_seasons` | How two seasons differ and how to tell them apart |
| `list_seasons` | All 12 seasons and the 4 families |
| `face_shape_from_measurements` | Face shapes ranked from length and widths |
| `get_face_shape_advice` | Haircuts, glasses and beards for a face shape |
| `list_face_shapes` | The seven face shapes |

## Try it

- What colors suit a Soft Autumn, and what should I avoid?
- Compare True Winter and Deep Winter.
- What haircuts suit an oval face?

The server takes text and numbers only. Photo tools run in your own browser at [shapeandseason.com](https://shapeandseason.com/face-shape-detector). [Setup guide](https://shapeandseason.com/mcp) · [Privacy](https://shapeandseason.com/privacy) · [Terms](https://shapeandseason.com/terms) · hello@shapeandseason.com
