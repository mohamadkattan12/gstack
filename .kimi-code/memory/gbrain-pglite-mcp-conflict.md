---
name: gbrain-pglite-mcp-conflict
description: "gbrain on PGLite can't index code while the always-on MCP server runs (single-connection)"
metadata: 
  node_type: memory
  type: project
  originSessionId: 7d6e523f-d354-4d4e-aab3-5077e1333880
---

The user's gbrain (set up 2026-06-24) uses the **PGLite** local engine at
`~/.gbrain/brain.pglite`, embeddings `voyage:voyage-code-3`, Voyage key pulled
from GCP secret `crm-api-voyage-api-key` (project `soroor`), MCP registered at
user scope in `~/.claude.json`.

**The constraint:** PGLite is single-connection. Claude Code's always-on
`gbrain serve` (the MCP) holds the DB, so:
- CLI `gbrain ...` and the `/sync-gbrain` orchestrator time out (connect timeout).
- No Minions worker can start (it needs a 2nd DB connection), so MCP
  `submit_job` code-sync jobs sit `waiting` forever.
- MCP `sources_add` with a local `path` did NOT persist `local_path` (path-mode
  looks half-wired; its real feature is `url` remote clones).

So on PGLite you can store/search notes via the MCP, but **CRM code indexing
(code-def/code-refs/semantic-over-code) is blocked**. The user chose to stop
there for now (not index code).

**To enable code search later:** switch engine to Supabase Postgres
(`/setup-gbrain --switch`) — concurrent connections let serve + sync coexist.
Or one-time: kill `gbrain serve`, run CLI `/sync-gbrain --full` from the repo,
restart Claude Code. See [[gbrain-voyage-key-source]].
