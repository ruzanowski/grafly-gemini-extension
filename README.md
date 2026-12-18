# Grafly for Gemini CLI

Grafly is a data visualization tool with official statistics built in. This extension connects
Gemini CLI to the Grafly MCP server, so you can ask for a figure, a trend, a comparison or a
ranking and get sourced numbers plus a link to the chart.

Data: World Bank, IMF, Eurostat, Our World in Data, EIA and NATO. Every answer names its source
and license. Read only, no account and no API key needed.

## Install

```bash
gemini extensions install https://github.com/ruzanowski/grafly-gemini-extension
```

## Try

- "GDP per capita of Poland and Spain since 2000, as a chart."
- "Where does Germany rank in the EU on inflation in 2024?"
- "Compare Poland with the EU average on unemployment."

## Tools

| Tool | What it does |
| --- | --- |
| `search_indicators` | Finds an indicator id from plain words |
| `get_series` | Reads yearly values for countries or groups |
| `compare` | Ranks a country against a group |
| `list_groups` | Lists country groups (EU, NATO, G7 and more) |
| `chart_link` | Opens the chart in the Grafly editor, plus a PNG |

Server: `https://api.grafly.com/mcp` (streamable HTTP, no auth).
Docs: https://grafly.com/docs/developers/mcp · Privacy: https://grafly.com/legal/privacy ·
Support: https://grafly.com/contact

Graf your story.

## MCP registry

This repository is the public home of the Grafly MCP server listing. `server.json` is the entry
published to the official MCP registry as `com.grafly/grafly`. The server itself is hosted at
`https://api.grafly.com/mcp`; its source is not public.
