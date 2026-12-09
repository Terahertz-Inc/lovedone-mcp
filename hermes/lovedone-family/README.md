# LovedOne Family Inbox

Hermes plugin that connects one family household to the hosted LovedOne Family Inbox MCP.

LovedOne gives an aging parent a private `@lovedone.app` address for doctors, pharmacies, insurers, and attorneys. Messages land in one shared inbox the whole family can see. This plugin is **senior tech support and family coordination** — not a medical device and not clinical advice.

- Product: [lovedone.app](https://lovedone.app)
- Family app: [inbox.lovedone.app](https://inbox.lovedone.app)
- Agent docs: [inbox.lovedone.app/agents](https://inbox.lovedone.app/agents)
- MCP spec: [docs.lovedone.app/mcp-family](https://docs.lovedone.app/mcp-family)

## What it does

This package is a Portable Agent Plugins v1 connector (`plugin.json` + `mcp.json` + `skills/`). It does not run a local server. Every `tools/call` goes to `https://api.lovedone.app/mcp/v1` over Streamable HTTP with `Authorization: Bearer ${LOVEDONE_API_KEY}`.

The plugin marks the MCP server **untrusted**, so Hermes asks before write-capable tools. The live tool list is served by that remote endpoint and is not frozen in this pin.

## Use cases for families and caregivers

- See who is on the household and each loved one's `@lovedone.app` inbox address.
- Summarize recent Family Inbox mail (subject, sender, plaintext preview) so siblings stay aligned.
- Read one message as plaintext when you need the full text (HTML and attachment bytes are not returned).
- Invite a sibling as a coordinator or viewer.
- Mint a short-lived LovedOne Soft link code so an agency can attach that loved one as a client.
- Reply to an inbox message from the same family-inbox address the web app uses.
- Check setup state and, when asked, onboard a loved one (creates the workspace on first use and allocates their inbox address).

Viewers can read. Invites, provider codes, replies, and onboarding need an owner or coordinator (and OAuth `care_circle:write` when the caller is OAuth).

## Setup

Requires Hermes `>=0.21.6`.

```bash
hermes plugins install lovedone-family
hermes plugins enable lovedone-family
```

1. Sign in at [inbox.lovedone.app](https://inbox.lovedone.app).
2. Mint a family MCP key at [inbox.lovedone.app/settings/mcp-keys](https://inbox.lovedone.app/settings/mcp-keys).
3. Set `LOVEDONE_API_KEY` to that key (the value Hermes substitutes into `mcp.json`).

A LovedOne Soft (agency) key on this endpoint is rejected (`WRONG_SURFACE`). Use the [lovedone-soft](https://hermes-agent.nousresearch.com/marketplace/lovedone-soft) plugin for agency ops.

Inbox messages are personal. Use a client you trust with that data, do not paste production keys into chat, and revoke keys you no longer need.

## Tools

Served by `https://api.lovedone.app/mcp/v1` (family inbox, version 0.5.0). Confirm with `tools/list` after connect.

| Tool | Access | What it does |
|---|---|---|
| `ping` | Read | Smoke test: caller uid, tenant, and auth method. |
| `get_user_profile` | Read | Signed-in user and linked family workspace. |
| `get_onboarding_status` | Read | Setup state: workspace, loved ones, inbox addresses, next steps. |
| `list_loved_ones` | Read | Loved ones: id, name, Family Inbox address. |
| `list_family_members` | Read | People on the workspace: role, relationship, invite status. |
| `list_inbox_messages` | Read | Recent messages for one loved one (subject, sender, plaintext preview). |
| `get_inbox_message` | Read | One message as plaintext. |
| `onboard_loved_one` | Write | Creates the workspace on first use and allocates a `@lovedone.app` address. Confirm authorization with the user first. |
| `invite_family_member` | Write | Invite a family member by email as coordinator or viewer. |
| `create_provider_code` | Write | Mint a short-lived Soft provider link code for one loved one. |
| `reply_to_inbox_message` | Write | Send a plaintext reply to a Family Inbox message. |

The bundled skill `skills/lovedone-family` tells Hermes to ping and load the profile, then list loved ones and inbox messages, and to confirm before writes.

## Disclosure

- **Hosted-only.** All tool calls go to `api.lovedone.app`. Nothing in this folder implements the MCP tools locally.
- **Secret.** `LOVEDONE_API_KEY` is required. Hermes injects it as a Bearer token; this package never reads `.env` files itself.
- **Writes are gated.** The server is marked untrusted. Write tools change household state (onboard, invite, provider codes, replies).
- **Not healthcare.** Senior tech support and Family Inbox coordination only. Do not treat output as clinical advice.

## Links

- [lovedone.app](https://lovedone.app) · [Privacy](https://lovedone.app/privacy) · [Terms](https://lovedone.app/terms)
- Support: support@lovedone.app
- Source: [Terahertz-Inc/lovedone-mcp](https://github.com/Terahertz-Inc/lovedone-mcp) (`hermes/lovedone-family`)
- License: MIT
