# MTE: Andamento Processual

### MTE: Andamento Processual for Claude, ChatGPT and AI agents

MTE: Andamento Processual, official-source lookup. Platform-hosted, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `MTE: Andamento Processual` and **URL** `https://api.mcp.ai/p_mte_andamento_processo`.

### Cursor

[➕ Install MTE: Andamento Processual in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=mte_andamento_processo&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9tdGVfYW5kYW1lbnRvX3Byb2Nlc3NvIn0=)

### VS Code (Copilot Chat)

[➕ Install MTE: Andamento Processual in VS Code](vscode:mcp/install?name=mte_andamento_processo&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_mte_andamento_processo%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_mte_andamento_processo
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
Look up MTE: Andamento Processual
```

---

## 1 tool available

| Tool | Description |
|---|---|
| `mte_andamento_processo_consultar` | MTE: Andamento Processual, consulta em fonte oficial. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Prepaid credit wallet, pay per use. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Read-only**, no tool changes data at the source.
- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.

**Can I use it with my own agent (not Claude/Cursor)?**
Yes, any client that speaks MCP over HTTP. URL: `https://api.mcp.ai/p_mte_andamento_processo`.


---

## Support

- 📧 [mte_andamento_processo@mcp.ai](mailto:mte_andamento_processo@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mte_andamento_processo-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_mte_andamento_processo` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
