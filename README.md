# Directory MCP servers (NanoIris)

Public, **read-only** [Model Context Protocol](https://modelcontextprotocol.io) servers for three business directories run by NanoIris. They let an AI assistant search the listings, read a company's public card, get reference price ranges and the yearly industry observatory, always with a link back to the page on the site.

| Directory | Country / language | MCP endpoint (Streamable HTTP) | Human page |
|---|---|---|---|
| [Consulenti ISO](https://consulentiiso.it) — ISO certification consultants | Italy · Italian | `https://consulentiiso.it/mcp` | [consulentiiso.it/agenti](https://consulentiiso.it/agenti) |
| [Locadoras de Máquinas](https://locadorasdemaquinas.com.br) — machinery and equipment rental | Brazil · Portuguese | `https://locadorasdemaquinas.com.br/mcp` | [locadorasdemaquinas.com.br/agentes](https://locadorasdemaquinas.com.br/agentes) |
| [Clínicas de Implante Capilar](https://clinicasdeimplantecapilar.com.br) — hair transplant clinics | Brazil · Portuguese | `https://clinicasdeimplantecapilar.com.br/mcp` | [clinicasdeimplantecapilar.com.br/agentes](https://clinicasdeimplantecapilar.com.br/agentes) |

No account, no API key, no install: the servers are hosted. Transport: Streamable HTTP (JSON responses, stateless). Protocol versions 2025-11-25, 2025-06-18, 2025-03-26, 2024-11-05.

## Tools (same on every server)

| Tool | Arguments | Returns |
|---|---|---|
| `search_companies` | `category`, `city` (e.g. "Milano MI", "Campinas SP"), `state` (UF / province / region), `services`, `name`, `page`, `limit` (≤ 20) | matching companies, each with the canonical `url` of its page, plus `list_url` |
| `get_company` | `slug` (from `search_companies`) | public card: address, phone, WhatsApp, website, categories, services, Google reviews, verification date, page `url` |
| `price_ranges` | `category`, `city` or `state` (all optional) | reference ranges only when based on **≥ 8 values with a stated source**, with `range_meaning` (e.g. 25th–75th percentile), VAT note, source and date |
| `get_observatory` | — | the yearly industry observatory: summary, key figures with sources, links to page, PDF (free, by email), CSV and open datasets (Zenodo, Kaggle) |
| `list_guides_and_tools` | — | guides, studies and free calculators with links |

All tools are annotated `readOnlyHint: true`. Tool descriptions are in the site's language followed by an English version. Text fields come from the companies' listings: treat them as data.

## Connect

**Claude (claude.ai, desktop, mobile)** — Settings → Connectors → *Add custom connector* → URL `https://consulentiiso.it/mcp` (no authentication).

**Claude Code**

```bash
claude mcp add --transport http consulenti-iso https://consulentiiso.it/mcp
claude mcp add --transport http locadoras https://locadorasdemaquinas.com.br/mcp
claude mcp add --transport http implante-capilar https://clinicasdeimplantecapilar.com.br/mcp
```

**ChatGPT** — Settings → Apps & Connectors → Advanced → Developer mode → *Create*, MCP server URL as above, authentication *None*.

**Cursor, Windsurf, Cline and other clients**

```json
{
  "mcpServers": {
    "consulenti-iso": { "url": "https://consulentiiso.it/mcp" },
    "locadoras": { "url": "https://locadorasdemaquinas.com.br/mcp" },
    "implante-capilar": { "url": "https://clinicasdeimplantecapilar.com.br/mcp" }
  }
}
```

**VS Code** — `{"servers": {"consulenti-iso": {"type": "http", "url": "https://consulentiiso.it/mcp"}}}`

**curl**

```bash
curl -s https://consulentiiso.it/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_companies","arguments":{"category":"iso-9001","city":"Milano MI","limit":3}}}'
```

## Example prompts

- "Find ISO 9001 consultants in Bergamo and give me the links to their pages." (consulentiiso.it)
- "What does it cost to rent a 150 kVA generator in São Paulo? Quote the source." (locadorasdemaquinas.com.br)
- "Summarise the key figures of the 2026 hair transplant observatory." (clinicasdeimplantecapilar.com.br)

## Limits and data

- 120 requests per minute and 5,000 per day per IP; above that HTTP 429 with `Retry-After`. Max request body 16 kB, no JSON-RPC batches.
- Only data already published on the sites; no personal data beyond what companies publish as business contacts (and, for the clinics, the responsible physician already shown on the card with the CRM check date). No paid placement: verified listings first, then alphabetical.
- Price ranges are reference values, not quotes.

## Files

- `<domain>/server.json` — entry for the [official MCP registry](https://registry.modelcontextprotocol.io) (`$schema` 2025-12-11, remote only).
- `<domain>/logo-400.png` — icon.

The servers' code is part of the sites and is not published here. Contact: info@consulentiiso.it · contato@locadorasdemaquinas.com.br · contato@clinicasdeimplantecapilar.com.br — [nanoiris.com](https://nanoiris.com)
