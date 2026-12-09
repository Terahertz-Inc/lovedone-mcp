# LovedOne Soft

Hermes plugin that connects one home-care agency to the hosted LovedOne Soft MCP.

LovedOne Soft is the office-staff surface for agencies: clients, visits, visit notes, invoices, and scheduling. When a client is linked to a family inbox, a visit note is copied there so relatives can see it. This plugin is **senior tech support / agency ops** — not a medical device and not clinical advice.

- Product: [lovedone.app](https://lovedone.app)
- Agency portal: [soft.lovedone.app](https://soft.lovedone.app)
- Agent docs: [soft.lovedone.app/agents](https://soft.lovedone.app/agents)
- MCP spec: [docs.lovedone.app/mcp-vendor](https://docs.lovedone.app/mcp-vendor)

## What it does

This package is a Portable Agent Plugins v1 connector (`plugin.json` + `mcp.json` + `skills/`). It does not run a local server. Every `tools/call` goes to `https://api.lovedone.app/mcp/vendor/v1` over Streamable HTTP with `Authorization: Bearer ${LOVEDONE_SOFT_API_KEY}`.

The plugin marks the MCP server **untrusted**, so Hermes asks before write-capable tools. The live tool list is served by that remote endpoint and is not frozen in this pin.

## Use cases for agency staff and family coordination

- Confirm which agency the key belongs to (id, name, slug, plan, caller role).
- List the agency's clients and whether each is linked to a LovedOne family inbox.
- Pull one client plus recent visits and notes.
- Review visits across the agency or for one client, including scheduled visits.
- Log a visit note. If the client is linked to a family inbox, a copy is posted there so siblings see it.
- Schedule a visit for a client; it then appears in `list_visits`.
- List invoices this agency issued to families (amounts and status). LovedOne does not move money.

This plugin cannot open a family inbox, list sibling emails, or act as another agency. Families use the [lovedone-family](https://hermes-agent.nousresearch.com/marketplace/lovedone-family) plugin.

## Setup

Requires Hermes `>=0.21.6`.

```bash
hermes plugins install lovedone-soft
hermes plugins enable lovedone-soft
```

1. Sign in at [soft.lovedone.app](https://soft.lovedone.app).
2. Mint an agency MCP key under Settings → MCP keys (owner or admin).
3. Set `LOVEDONE_SOFT_API_KEY` to that key (the value Hermes substitutes into `mcp.json`).

A family-inbox key on this endpoint is rejected (`WRONG_SURFACE`).

Visit notes and client records can be sensitive. Use a client you trust with that data, do not paste production keys into chat, and revoke keys when staff leave.

## Tools

Served by `https://api.lovedone.app/mcp/vendor/v1` (LovedOne Soft, version 0.2.1). Confirm with `tools/list` after connect.

| Tool | Access | What it does |
|---|---|---|
| `ping` | Read | Smoke test: caller uid, tenant, and auth method. |
| `get_agency_profile` | Read | Agency id, name, slug, plan, and the caller's role. |
| `list_clients` | Read | This agency's clients, and whether each is linked to a family inbox. |
| `get_client` | Read | One client plus recent visits and notes. |
| `list_visits` | Read | Visit and note events for the agency or one client, including scheduled visits. |
| `list_invoices` | Read | Invoices this agency issued to families (amounts, status). |
| `add_visit_note` | Write | Log a note on a client; copies to a linked family inbox. |
| `schedule_visit` | Write | Create a scheduled visit for a client. |

The bundled skill `skills/lovedone-soft` tells Hermes to ping and load the agency profile, then list clients and visits, and to confirm before writes.

## Disclosure

- **Hosted-only.** All tool calls go to `api.lovedone.app`. Nothing in this folder implements the MCP tools locally.
- **Secret.** `LOVEDONE_SOFT_API_KEY` is required. Hermes injects it as a Bearer token; this package never reads `.env` files itself.
- **Writes are gated.** The server is marked untrusted. Write tools change agency records (notes, scheduled visits) and can copy a note into a linked family inbox.
- **Not healthcare.** Operational logistics only. Do not treat output as clinical advice.

## Links

- [lovedone.app](https://lovedone.app) · [soft.lovedone.app](https://soft.lovedone.app)
- [Privacy](https://lovedone.app/privacy) · [Terms](https://lovedone.app/terms)
- Support: support@lovedone.app
- Source: [Terahertz-Inc/lovedone-mcp](https://github.com/Terahertz-Inc/lovedone-mcp) (`hermes/lovedone-soft`)
- License: MIT
