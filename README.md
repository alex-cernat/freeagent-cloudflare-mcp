# FreeAgent → Claude Connector

A **remote, serverless** [MCP](https://modelcontextprotocol.io) connector that gives
Claude access to one FreeAgent company. It runs on a Cloudflare Worker (free plan),
with **nothing on your own machine**, and is deployed from this repo by GitHub Actions.

Connect it once in claude.ai and it works on web, desktop and phone:
*"which bank transactions are unexplained?"*, *"explain that £120 payment as
Computer software"*, *"draft an invoice for …"*, *"what does the tax timeline say I owe in January?"*

Forked from [silkyrich/freeagent-cloudflare-mcp](https://github.com/silkyrich/freeagent-cloudflare-mcp).
Changes in this fork:

- Generic server instructions (the original carried notes for one specific rental business).
- New tools: `list_expenses`, `get_profit_and_loss`, `get_tax_timeline`; `expenses` added to the write whitelist.
- Stricter update check: `update_record` only accepts a single record url
  (`/v2/<endpoint>/<id>`), so it can never hit sub-paths such as `send_email` or `transitions/mark_as_sent`.
- Deploys from GitHub Actions (`.github/workflows/deploy.yml`); the KV namespace id is no longer hard-coded.

## Design

- **`@cloudflare/workers-oauth-provider`** front door: the Worker is a full OAuth
  server that Claude speaks to; grants live in an `OAUTH_KV` namespace.
- **Upstream bridge**: `/authorize` redirects to FreeAgent's approval page,
  `/callback` exchanges the code and completes the grant.
- **`TokenStore` Durable Object**: the single authority for the FreeAgent token
  chain. All refreshes go through it, and a 6-hourly cron keeps the chain warm.
- **Owner lock**: the first FreeAgent identity to authorize owns the deployment.
  Anyone else is rejected before a grant exists. Connect straight after the first deploy.
- **Secrets** (`FREEAGENT_CLIENT_ID/SECRET`, `COOKIE_ENCRYPTION_KEY`) are Worker
  secrets set by the workflow from GitHub repository secrets, never in this repo.

## Writes: journalled and undoable

| Guard | How |
|---|---|
| Whitelist | Only `contacts, projects, properties, invoices, recurring_invoices, bills, bank_transaction_explanations, expenses` are writable |
| Single records only | Updates must target `/v2/<endpoint>/<id>`; no sub-paths (send, transitions) |
| No delete tool | Deletion only happens by undoing a journalled create |
| Before-images | `update_record` snapshots the prior state into the journal first |
| Undo | `undo_change` deletes a created record or restores an updated one |
| Audit trail | `list_changes` shows every write this connector has made |
| Drafts only | Invoices are created as drafts; the connector cannot send or email anything |
| No auto-emails | Email flags on recurring invoices are forced off, on create, update and undo |
| Confirm flag | Every write tool requires `confirm: true` and tells Claude to show the user first |

In claude.ai you can also set `create_record`, `update_record` and `undo_change`
to **Needs approval** in the connector's tool permissions, so every write waits for your click.

## Tools

**Read**: `get_company`, `list_contacts`, `list_projects`, `list_properties`,
`list_invoices`, `list_bills`, `list_expenses`, `list_bank_accounts`,
`list_bank_transactions`, `list_bank_transaction_explanations`, `list_categories`,
`get_profit_and_loss`, `get_tax_timeline`, `get_resource`, `connection_status`.

**Write**: `create_record`, `update_record`, `list_changes`, `undo_change`.

## Set up (no local tools needed)

1. **Cloudflare** (free): sign up, open **Workers & Pages** once and choose your
   workers.dev subdomain. Then **My Profile → API Tokens → Create Token →
   "Edit Cloudflare Workers"** template. Note the token and your **Account ID**.
2. **FreeAgent developer app** (free): sign up at [dev.freeagent.com](https://dev.freeagent.com),
   create an app, note its **OAuth identifier** and **OAuth secret**.
3. **GitHub repository secrets** (Settings → Secrets and variables → Actions):
   `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, `FREEAGENT_CLIENT_ID`, `FREEAGENT_CLIENT_SECRET`.
4. **Deploy**: Actions → **Deploy to Cloudflare** → Run workflow. The run summary
   shows the two URLs you need next.
5. **Redirect URI**: in your FreeAgent app, add
   `https://freeagent-claude-connector.<your-subdomain>.workers.dev/callback`.
6. **Connect**: claude.ai → Settings → Connectors → Add custom connector →
   `https://freeagent-claude-connector.<your-subdomain>.workers.dev/mcp`, then sign in
   to FreeAgent and approve. Do this straight away: the first login owns the connector.

Claude Code: `claude mcp add --transport http freeagent https://<worker>/mcp`.

**Sandbox first?** Add `"vars": { "FREEAGENT_API_BASE": "https://api.sandbox.freeagent.com" }`
to `wrangler.jsonc` and authorize with a [sandbox account](https://signup.sandbox.freeagent.com/signup).

Local alternative to steps 3–4: `npm install && ./setup.sh` (uses `wrangler login`).

## Ops

The `/admin` endpoints take `COOKIE_ENCRYPTION_KEY` as a bearer token. The workflow
sets a random key on each deploy unless you add your own as the repository secret
`COOKIE_ENCRYPTION_KEY` (then re-run the workflow).

```bash
# token freshness + journal size
curl -s -H "Authorization: Bearer $KEY" https://<worker>/admin/status
# force a keep-alive tick
curl -s -X POST -H "Authorization: Bearer $KEY" https://<worker>/admin/cron
# release the owner lock (to reconnect with a different FreeAgent login)
curl -s -X POST -H "Authorization: Bearer $KEY" https://<worker>/admin/release-owner
```

Free-plan notes: Workers Free allows 100,000 requests a day and includes SQLite-backed
Durable Objects, KV and the one cron trigger this uses.
