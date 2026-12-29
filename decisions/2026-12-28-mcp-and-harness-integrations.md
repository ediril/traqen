# MCP And Local Harness Integrations

Date: 2026-12-28 (updated 2026-12-29)

## Decision

Traqen stays a focused, local-first, non-chat work tracker — explicitly
positioned as an alternative to chat-centric personal assistant and agent
workspaces (such as Grok Bot, OpenBot, Hermes, Nuphos, and OpenMausBot). Chat
works well for one-off questions and exploration, but poorly for keeping track
of 10–30 ongoing work threads across tools over days and weeks. To track live
state across corporate tools without requiring per-app IT approval, Traqen uses
a tiered retrieval architecture — cheapest and most deterministic first:

1. **Direct zero-token fetchers (preferred, no AI):**
   - Public web pages and native APIs where already simple (GitHub).
   - **Direct MCP client (OAuth 2.1 + PKCE + Dynamic Client Registration)** for
     MCP servers that allow independent clients to register dynamically.
     Traqen calls MCP tools directly via JSON-RPC (`tools/call`) with zero LLM
     tokens and stores the DCR `client_id` + encrypted tokens locally.
   - Proven live end-to-end against real work items (2026-12-28) and personal
     accounts (2026-12-29) with zero LLM tokens on Atlassian
     (`https://mcp.atlassian.com/v2/mcp`, Jira via `getJiraIssue`,
     `has_refresh_token=True`, rotating refresh tokens, narrow read-only scopes
     `offline_access read:me read:jira:agent-interface
     read:confluence:agent-interface` passing the site hostname directly as
     `cloudId` without needing `read:account` or
     `getAccessibleAtlassianResources`), Notion (`https://mcp.notion.com/mcp`,
     pages via `notion-fetch`, `has_refresh_token=True`, rotating refresh
     tokens), and self-hosted Google Workspace MCP (Google Docs and Google
     Sheets via `drive_get_file_metadata`, `has_refresh_token=True`).
   - DCR client storage must preserve an optional `client_secret` even when
     registering with `token_endpoint_auth_method="none"` (Atlassian DCR
     returns one; Notion does not) and serialize token refreshes per user and
     provider because both Atlassian and Notion rotate refresh tokens.

2. **Batched local AI harness fallback (for DCR-blocked MCP servers):**
   - For MCP servers that block independent DCR — notably Slack
     (`https://mcp.slack.com/mcp`, no registration endpoint) and Figma
     (`https://mcp.figma.com/mcp`, `403 Forbidden` outside Figma's catalog) —
     Traqen invokes the user's already-configured local CLI harness (`agy`,
     `claude`, or `codex`) in headless structured-JSON mode.
   - All due links for a harness are **batched into a single call** on a calm
     cadence (e.g., every 15 minutes during active use, plus manual refresh)
     using a fast/lightweight model where available.
   - **Slack tracking scope:**
     - **Threads** (and later Canvases/Lists) are tracked incrementally every
       ~15 minutes by passing each thread's saved `LatestTs` watermark as
       `oldest` with `response_format="concise"` and
       `include_structured_content=true`, so quiet threads fetch zero history
       and active threads fetch only the root message plus strictly newer
       replies (delta count added to stored `Replies`).
     - **Channels** are not polled every 15 minutes for raw message counts; if
       supported later, they run on a daily or on-demand relevance cadence
       scoped to the traq's topic.

3. **Explicitly rejected mechanisms:**
   - **Reusing another app's pre-registered OAuth `client_id`** (e.g.
     Anthropic's Slack MCP client ID) — spoofs another app's identity,
     violates ToS/audit integrity, and breaks if rotated.
   - **Background browser/cookie scraping** (Playwright reusing Chrome cookies
     or opening background tabs) — violates vendor ToS, risks EDR/Keychain
     alerts, breaks on Google Docs/Sheets `<canvas>` rendering and heavy SPAs,
     and marks unread Slack threads as read. (An optional browser extension for
     explicit active-tab capture, upgrading the bookmarklet, remains fine
     later.)
   - **Rebuilding Traqen inside a chat-centric personal assistant or agent
     desktop app** (Grok Bot, OpenBot, Hermes, Nuphos, OpenMausBot) — undermines
     Traqen's core premise that chat is a poor interface for tracking ongoing
     work.

## Why

Live probes (2026-12-28, re-verified on personal accounts 2026-12-29) showed
that independent MCP DCR is **not** universal: Atlassian, Notion, and
self-hosted MCP servers allow it (`201 Created`, and org or personal users can
self-authorize), whereas Slack (`mcp.slack.com` — no DCR, no CIMD,
`client_secret_post` only), Figma, GitHub, and Google's hosted Drive MCP
(`drivemcp.googleapis.com/mcp/v1` — delegates to `accounts.google.com`, no DCR)
reject unregistered clients. Calling DCR-open MCPs directly avoids wasting LLM
tokens and keeps checks fast and deterministic, while delegating DCR-blocked
tools to whichever authorized local harness the user already has (`agy` with an
org-provisioned connector, `codex` with `slack@openai-curated`, or `claude`
with `claude.ai` Connectors) solves Slack without requiring corporate or custom
Slack app setup.

## Source Matrix (Empirically Verified 2026-12-28 / 2026-12-29)

| Source | Tracked URLs | Retrieval Tier | What Traqen Retrieves |
|---|---|---|---|
| **Jira / Confluence** | Issue, epic, page (`*.atlassian.net`) | Direct MCP (`mcp.atlassian.com/v2/mcp`, proven live) | Status, assignee, comments, updated time, summary |
| **Notion** | Page, database (`notion.so`, `app.notion.com`, `*.notion.site`) | Direct MCP (`mcp.notion.com/mcp`, proven live) | Title, last-edited time, markdown content, discussions |
| **Google Docs / Sheets** | Doc, Sheet, Slide (`docs.google.com`) | Direct MCP if user has a DCR-open Workspace MCP (proven live); else local harness (`drivemcp.googleapis.com` has no DCR) or Google Picker (`drive.file`) | `modifiedTime`, `name`, `size`, `trashed`, `drive_list_comments` (avoid `drive_list_revisions`: editor-only and oldest-first) |
| **Slack** | Threads (15-min); Channels (daily/on-demand relevance only) | Local harness (`agy` / `claude` / `codex` — proven live on `agy` at work and `codex exec` + `slack@openai-curated` on personal) — `mcp.slack.com` has no DCR/CIMD | `LatestTs`, `Replies` (delta + previous), root title, optional delta summary since `oldest` |
| **Figma** | File / frame (`figma.com`) | Local harness (or Figma REST API) — `mcp.figma.com` returns `403` outside catalog | File metadata / comments |
| **GitHub** | Issue, PR (`github.com`) | Native REST API (already built) — `api.githubcopilot.com/mcp/` has no DCR | State, reviews, comments, updated time |

## Mechanism And Boundaries

- **Unchanged UX:** Users still create traqs and attach URLs. Traqen routes
  each URL to the best configured retrieval tier behind the scenes, compares
  against the prior snapshot, and only spends LLM tokens when a source requires
  the harness or when a meaningful change needs summarizing.
- **Deterministic diffing vs. AI preview (and raw tool-output extraction):**
  Traqen's `describe_changes` compares verbatim source metadata fields (Jira
  status/updated, Slack `Replies` and `LatestTs`, Google Drive `modifiedTime` /
  revision ID) so LLM rewording never causes false "changed" notifications.
  Summaries live in `preview` (shown, not diffed). Live Codex tests (2026-12-29)
  showed that *every* model (`gpt-6.3-astra`, `gpt-6.2-sol`, and `gpt-6-luna`)
  occasionally rewrites URLs when echoing structured JSON; because `codex exec
  --json` emits the raw `mcp_tool_call` `arguments` and
  `result.structured_content`, Traqen should extract deterministic fields
  (`(channel_id, message_ts)`, `LatestTs`, `updated`, reply delta, root title)
  directly from raw tool events in Python, detect any skipped batch item
  deterministically, and use a fast model (`gpt-6-luna`: ~13s / ~42k input
  tokens vs. ~25s / ~70k on default `gpt-6.3-astra`) solely to dispatch the
  batched reads and write optional display-only `preview` text.
- **Prompt-injection boundary:** Any harness invocation reading untrusted
  external messages or tickets must be restricted to **read-only tools** (no
  shell execution, no write MCP tools) and validated against a strict JSON
  Schema matching Traqen's `Snapshot` contract. Verified on `codex exec`
  (2026-12-29): `--ephemeral --sandbox read-only` plus
  `-c 'apps.<slack_app_id>.default_tools_enabled=false'` and
  `-c 'apps.<slack_app_id>.tools.slack_read_thread.enabled=true'` reduces the
  exposed Slack surface from 42 tools (23 write/mutation) to 1 read-only tool
  (`slack_read_thread`). Note that Notion MCP only offers `scope=default`, so
  read-only usage on Notion is enforced client-side by calling only read tools
  (`notion-fetch`, `notion-get-comments`).
- **Provider-independent `live/` layer:** Native APIs, direct MCP fetchers,
  local harness fetchers, and any future Traqen-exposed MCP server/skill (for
  agent-initiated updates) all feed Traqen's existing `Snapshot` contract
  (`live` / `unavailable` / transient failure), keeping the UI, SQLite schema,
  and change-detection engine decoupled from how a source is retrieved.
