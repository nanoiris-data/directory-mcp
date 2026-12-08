# Installing the directory MCP servers (for AI agents such as Cline)

These are **remote, hosted** MCP servers: there is nothing to clone, build or run, and no API key.

1. Add one or more of these entries to the MCP settings file (e.g. `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "consulenti-iso": { "type": "streamableHttp", "url": "https://consulentiiso.it/mcp" },
    "locadoras": { "type": "streamableHttp", "url": "https://locadorasdemaquinas.com.br/mcp" },
    "implante-capilar": { "type": "streamableHttp", "url": "https://clinicasdeimplantecapilar.com.br/mcp" }
  }
}
```

2. Check the connection by calling the tool `list_guides_and_tools` (no arguments) on one server. It must return a JSON object with `guides` and `directory`.

3. Then use `search_companies` (e.g. `{"category":"iso-9001","city":"Milano MI"}` on consulentiiso.it) and always show the user the `url` of each result.

Tools on every server: `search_companies`, `get_company`, `price_ranges`, `get_observatory`, `list_guides_and_tools` (all read-only). Details: README.md.
