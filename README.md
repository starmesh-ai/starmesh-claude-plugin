# Starmesh Claude plugin

Claude skills plus a remote MCP connector for asking sales, CX, and product
questions against Starmesh conversation data.

Install this package — not the Starmesh Chat app repo. After install, Claude
connects to the hosted MCP at
`https://starmesh-chat-253410410619.us-central1.run.app/mcp`.

## Install

| Where | Steps |
|---|---|
| Claude Desktop | Customize → Plugins → Add marketplace → `starmesh-ai/starmesh-claude-plugin`, then install **Starmesh** |
| Claude Code | `/plugin marketplace add starmesh-ai/starmesh-claude-plugin` then `/plugin install starmesh-mcp@starmesh` |

Then Connect (Desktop) or `/mcp` → `Starmesh` → Authenticate (Claude Code)
and continue with Google. Free accounts use sample data in one click; your
own CRM and calls are on paid plans, set up in the Starmesh web app. See
[SETUP.md](SETUP.md).

## Teams

Members of a Starmesh team get answers by role: a Rep reads their own book, a
Lead their team, an Admin everyone. Leads and Admins say "my book" to narrow an
answer to themselves. The team's plan and CRM are set up by its Admin in the
web app.

## Promotion in results

Starmesh promotes its own paid plan in one place. For a free account reading
the sample book, a tool result can carry an `upgrade_note`, and Claude then ends
that answer with one short line starting "A note from Starmesh:" that links to
the plans page. It appears at most once every dozen answers and at least 30 minutes apart,
only on the sample book, and never inside the facts, quotes or numbers of an
answer. There are no affiliate links and no
third-party advertising.

## People and performance

Starmesh does not score, grade or rank named people. Ask about a person and you
get their deals, their calls and notes on one call at a time, with quotes. Team
figures are totals with no names. Asking "who is best" returns the team figure
and the calls or deals worth a look, not a ranking.

## After install

Try `/pipeline-tour` for a first look. Load `starmesh-core` before any
other Starmesh skill. Ask things like:

- "How is the Acme deal doing?"
- "What are we hearing on pricing?"
- "Why do we lose?"

Every number needs its query citation URL. Every quote needs its quote
citation URL. See `skills/starmesh-core/SKILL.md`.

If the MCP is not connected, follow [SETUP.md](SETUP.md) or load the
`setup` skill.

## What's in the package

| Path | Role |
|---|---|
| `.claude-plugin/plugin.json` | Plugin identity |
| `.claude-plugin/marketplace.json` | Catalog so `/plugin marketplace add` works |
| `.mcp.json` | Remote Starmesh MCP |
| `skills/` | Analysis skills (`starmesh-core`, lenses, question skills) |
| `SETUP.md` | How to connect the MCP |

## Validate locally

```bash
claude plugin validate .
```

Pack from the chat repo (source of truth for skills):

```bash
./scripts/pack-claude-plugin.sh
```
