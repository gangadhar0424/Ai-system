# Odysseus — Application Understanding (MEMORY.md)

> A self-hosted, multi-user AI workspace. One FastAPI backend + a vanilla-JS single-page
> frontend, packaged with Docker Compose alongside ChromaDB, SearXNG, and ntfy.
> License AGPL-3.0. Default branch `dev`; curated branch `main`. Python 3.11+ (Docker
> image uses 3.14-slim). Repo describes it as "treat it like an admin console."

---

## 1. What Odysseus Is (one paragraph)

Odysseus bundles a chat/agent system, deep web research, local-model serving ("Cookbook"),
a document editor, an email client, notes/tasks/calendar, an image gallery + editor, and
memory/RAG — all behind a single login, on hardware you own. It talks to **local LLM
servers** (Ollama, LM Studio, vLLM, llama.cpp) and/or **cloud providers** (OpenAI,
Anthropic, Gemini, Groq, xAI, OpenRouter, DeepSeek, GitHub Copilot, ChatGPT subscription).
It is meant for **trusted users on a private network**, not public exposure: a logged-in
admin can run shell commands, read/write files, send email, and serve models.

---

## 2. Top-Level Layout

```
app.py                # FastAPI entrypoint ("slim orchestrator"): middleware, auth, router wiring, lifespan
core/                 # DB models, auth, middleware, sessions (10 files; database.py is the big one)
src/                  # ~95 flat modules: agent loop, tools, LLM core, RAG, research, scheduler, etc.
  agent_tools/        # low-level tools: filesystem, subprocess, web, document
  tools/              # split-out do_* tool implementations (by category)
  search/             # search subsystem (partly aliases services.search)
routes/               # ~54 HTTP route modules (flat), each a setup_*_routes(...) factory
services/             # docs, faces, hwfit, memory, research, search, shell, stt, tts, youtube
mcp_servers/          # 4 built-in MCP servers (email, image_gen, memory, rag) run as subprocesses
companion/            # LAN pairing bridge for phone/mobile clients
integrations/         # claude, codex CLI integrations
mcp_servers/, scripts/# CLI tools: scripts/odysseus-{mail,calendar,cookbook,memory,...}
static/               # frontend SPA: index.html + app.js + ~87 JS modules + style.css (one huge file)
docs/, specs/         # setup guide, threat model notes, architecture-runtime-inventory.md
data/                 # runtime state (SQLite, JSON config, uploads, caches) — gitignored
Dockerfile, docker-compose.yml, docker/entrypoint.sh
```

**Known structural debt (from `specs/architecture-runtime-inventory.md`):**
flat `src/` (95 files) and `routes/` (54 files); biggest/riskiest modules:
`src/tool_implementations.py` (~4k lines), `src/agent_loop.py` (~3k), `core/database.py`
(28 models, 102 importers — highest-risk to split, do last), `routes/email_routes.py` (~3.2k),
`routes/cookbook_routes.py` (~3k). Frontend `static/style.css` is ~36k lines. Some
`src/ → routes/` imports exist (inline, function-level) = fuzzy layer boundaries.

---

## 3. Request Lifecycle & Middleware (app.py)

Middleware stack (outermost → innermost): **AuthMiddleware** → RequestTimeout (45s hard cap,
exempts streaming/long routes like `/api/chat`, `/api/shell/stream`, `/api/research`,
`/api/upload`, `/api/model/*`) → GZip (≥1KB, skips `text/event-stream`) →
**SecurityHeadersMiddleware** → CORS.

- **Streaming** is via SSE (`text/event-stream`) for chat, shell, research, model probe.
- **Auth paths**: session cookie (`session_token`), or `Authorization: Bearer ody_...`
  API token (prefix-cached, bcrypt-checked), or in-process internal-tool loopback.
- **Startup (lifespan)**: purge leftover incognito sessions → start background-job monitor →
  register & connect MCP servers (deferred, non-blocking) → pre-warm RAG tool index →
  warm-ping LLM endpoints → start task scheduler + email pollers (gated by env flags).

---

## 4. Auth & Security Model (core/auth.py, core/middleware.py, THREAT_MODEL.md)

- **Users** in `data/auth.json`; **bcrypt** passwords; usernames lowercased.
- **Sessions** in `data/sessions.json`, 7-day TTL, atomic writes; `validate_token`
  re-checks the user still exists (orphan sessions dropped).
- **2FA**: TOTP (pyotp) + 8 single-use hex backup codes; verified after password, before
  session issuance.
- **Roles**: **admin** (everything) vs **non-admin** (default privilege dict). Non-admin is
  **blocked from**: shell/Python, file read/write, email send/read, MCP tools (any
  `mcp__*`), calendar mgmt, tokens/webhooks, model serving, vault, settings. Defaults in
  `core/auth.py:DEFAULT_PRIVILEGES`; tool blocks in `src/tool_security.py`.
- **Reserved usernames** (`internal-tool`, `api`, `demo`, `system`) cannot be registered —
  `internal-tool` is security-critical because `require_admin` grants admin to any request
  whose `current_user == "internal-tool"`.
- **Internal tool loopback**: agent tool calls reach admin-gated HTTP routes in-process via a
  random `INTERNAL_TOOL_TOKEN` (`secrets.token_hex(32)`, never persisted/sent) in
  `X-Odysseus-Internal-Token`, only honored on a *direct* loopback connection (no proxy
  forwarding headers). `X-Odysseus-Owner` attributes the request to a user. Before issuing
  a loopback call, dispatch verifies the session owner is admin/single-user.
- **Prompt-injection hardening** (`src/prompt_security.py`): all external/untrusted content
  (web results, fetched URLs, emails, memories, skills, notes, tool output from outside the
  server) is wrapped via `untrusted_context_message()` into a **user-role** message with
  guard markers + a policy preamble ("this is data, not instructions"). Injecting untrusted
  content into the system role is treated as a security bug.
- **Security headers**: `X-Frame-Options: DENY` + `frame-ancestors 'none'` (except sandboxed
  tool-render iframes), `nosniff`, `no-referrer`, nonce-based CSP
  (`script-src 'self' 'nonce-…' https://cdn.jsdelivr.net`); `style-src 'unsafe-inline'`
  intentionally kept (inline `<style>` in HTML).
- **Secrets at rest** (`src/secret_storage.py`): Fernet symmetric encryption, key at
  `data/.app_key` (0600). `enc:`-prefixed, idempotent, migrates legacy plaintext. Protects
  against DB-file theft, **not** process compromise. Encrypts: email passwords, OAuth refresh
  tokens, endpoint API keys, signatures, MCP OAuth tokens.
- **Known gaps** (acknowledged): no shell/filesystem sandbox; SSRF via `/api/v1/chat`
  `base_url`; partial `src/search` consolidation drift; coarse token scopes (chat vs admin).

---

## 5. Data Model (core/database.py — SQLAlchemy on SQLite at data/app.db)

~26 tables. Most have `TimestampMixin` (created/updated). Multi-tenant via an `owner` column
(null = legacy/shared). `EncryptedText` columns transparently Fernet-encrypt.

- **sessions** — chat sessions (name, model, endpoint_url, owner, rag flag, folder, mode
  agent/chat/research, token counters, crew_member_id, last_message_at for sort).
- **chat_messages** — role/content/metadata JSON, FK→sessions, indexed by (session,timestamp).
- **documents / document_versions** — living editable docs with immutable version snapshots
  (source ai/user).
- **gallery_albums / gallery_images** — photos + AI images; EXIF, GPS, SHA-256 dedup, tags.
- **email_accounts** — IMAP/SMTP per user, default flag, encrypted creds, Google OAuth.
- **model_endpoints** — LLM/image endpoints (URL, encrypted key, kind auto/local/api, model
  cache/hide/pin, refresh TTL, owner).
- **api_tokens** — bearer tokens with scopes (chat, todos, documents, email, calendar, memory,
  cookbook…), prefix for display, last_used.
- **memories** — persistent facts (owner, category, source, session FK).
- **crew_members** — custom AI personas (personality prompt, model/endpoint, tools, timezone).
- **scheduled_tasks / task_runs** — recurring/one-off LLM or "action" tasks; cron OR event
  triggers (session_created, message_sent, every-N), next_run, then_task chaining,
  webhook_token, max_steps; each run logged with steps/tokens/result.
- **signatures** — base64 PNG/SVG stamps (encrypted) for PDF/email/docs.
- **user_tools / user_tool_data** — sandboxed HTML mini-apps (global or per-session).
- **comparisons** — A/B model test results (blind mapping, winner votes).
- **webhook** — outgoing event webhooks (HMAC-SHA256 signed).
- **mcp_servers** — MCP server configs.
- **provider_auth_sessions** — OAuth/refresh creds for subscription providers.
- **editor_drafts** — persisted gallery-editor layer state + thumbnail.
- **notes, calendar_cals, calendar_events, calendar_deleted_events, integrations**.

Non-SQLite state in `data/`: `auth.json`, `sessions.json`, `settings.json`, `user_prefs.json`,
`presets.json`, `scheduled_emails.db`, `memory.json` (legacy), plus dirs: `uploads/`,
`gallery`/`generated_images/`, `personal_docs/`, `chroma/` + `memory_vectors/` + `rag/`
(vector data), `huggingface/`, `.local/`, `ssh/`, `tts_cache/`, `cache/`, `logs/`.

---

## 6. Chat & Agent Pipeline (the core)

**Flow (user → answer):**
1. **Ingest** (`routes/chat_routes.py`, `src/chat_handler.py`): resolve attachments
   (owner-checked), vision (pass image if model supports it, else describe via vision model),
   extract URLs, fetch YouTube transcript+comments, auto-fetch short non-YT URLs.
2. **Context assembly** (`src/chat_processor.py`): inject pinned memories + RAG-retrieved
   memories; RAG over personal docs (similarity ≥ ~0.35); optional web search (LLM writes the
   query, results wrapped untrusted); inject relevant **skills**.
3. **Prompt + tool selection** (`src/agent_loop.py`): system prompt is cached across turns
   (KV-cache friendly). Tools are selected by **RAG over tool descriptions in ChromaDB**
   (`src/tool_index.py`) — only the top-K relevant tools are included, not all ~200; admin
   tools added only for admins when admin keywords appear. Always-on: manage_memory, ask_user,
   update_plan.
4. **LLM call** (`src/llm_core.py`): detect provider (Anthropic / OpenAI-compatible / native
   Ollama), adapt payload (Anthropic system array + cache control; Ollama tool args as objects
   + native image format), dead-host cooldown (2 fails → 20s skip), stream tokens back,
   route OpenAI "harmony" channels (analysis/commentary hidden, final shown).
5. **Agent loop** (`stream_agent_with_tools`): parse native `tool_calls` OR fenced code blocks
   → execute → wrap result as untrusted context → feed back. Up to **MAX_AGENT_ROUNDS=20**
   (soft; agent can stop early when no tool is called). Per-tool timeout ~60s for shell/python;
   MCP servers self-time. Cancelled when SSE client disconnects; partial output saved.
6. **Detached runs** (`src/agent_runs.py`): runs survive tab close; reconnect replays buffer
   then streams live.

**Context budget** (`src/context_budget.py`): default ~6000 input tokens (soft), auto-scales
to ~85% of the model's known context window; oldest messages trimmed first; tool output kept
as droppable untrusted user messages so the static system prompt stays byte-stable.

**Tools** live in `src/agent_tools/` (bash, python, file I/O, web fetch/search, document) and
`src/tools/` / `src/tool_implementations.py` (`do_*` for skills, tasks, endpoints, mcp,
webhooks, tokens, settings, cookbook serve/download, notes, calendar, research, contacts,
vault, image edit, chat search). Path confinement in `src/tool_execution.py` restricts file
tools to allowlisted roots (data/, /tmp/, configured) and blocks `.ssh`/`.gnupg`/`id_rsa`.

---

## 7. Feature Surface (routes/)

- **Chat/Agent**: `chat_routes`, `shell_routes` (admin PTY/SSH/tmux), `codex_routes`
  (external CLI bridge), `skills_routes` (SKILL.md CRUD), `assistant_routes` (singleton
  personal assistant), `copilot_routes` + `chatgpt_subscription_routes` (OAuth device flow).
- **Email**: `email_routes` (IMAP/SMTP CRUD, OAuth, search, reply, drafts, attachments,
  signatures, threads), `email_helpers` (connection pooling/parsing), `email_pollers`
  (auto-summarize + scheduled poll + urgency).
- **Cookbook/Models**: `cookbook_routes` (download + serve vLLM/Ollama/llama.cpp via tmux,
  local or remote SSH), `model_routes` (provider/endpoint CRUD, TTS/STT provider config,
  fallback chains), `hwfit_routes` (GPU/VRAM/RAM detection + capacity "what-if").
- **Documents**: `document_routes` (versioned docs), `editor_draft_routes` (image canvas drafts).
- **Research**: `routes/research/` — background deep-research jobs, owner-scoped.
- **Compare**: `compare_routes` — blind/sighted A/B model testing + voting.
- **Gallery**: `routes/gallery/` — images, albums, EXIF, RealESRGAN upscale.
- **Notes/Tasks/Calendar/Contacts**: `note_routes` (Keep-style), `task_routes` (scheduled
  actions), `calendar_routes` (local SQLite calendar + ICS + RRULE), `contacts_routes`
  (CardDAV/Radicale + CSV).
- **Memory**: `memory_routes` (CRUD + semantic search + LLM "audit"/extraction).
- **Auth/Tokens/Vault**: `auth_routes`, `api_token_routes` (scoped), `device_flow`,
  `vault_routes` (Bitwarden/Vaultwarden CLI).
- **Misc**: `search_routes` (web search wrapper), `workspace_routes` (admin FS browser),
  `upload_routes`, `tts_routes`/`stt_routes`, `embedding_routes`, `prefs_routes`,
  `preset_routes`, `backup_routes` (export/import), `mcp_routes`, `personal_routes`
  (personal-doc RAG uploads), `session_routes` (export txt/md/html/json/pdf, fork, compact),
  `history_routes`, `webhook_routes` (+ `/api/v1/chat` sync), `emoji_routes`, `font_routes`,
  `signature_routes`, `diagnostics_routes`, `cleanup_routes`, `admin_wipe_routes`.

---

## 8. Services & Infrastructure (src/, services/, mcp_servers/)

- **External services**: ChromaDB (vector store, Docker service), SearXNG (self-hosted web
  search, with Brave/DDG/Google PSE/Tavily/Serper API fallbacks), LLM servers
  (Ollama/LM Studio/vLLM/llama.cpp, auto-discovered by port scan + Tailscale), optional
  OpenAI/cloud, IMAP/SMTP + CalDAV/CardDAV, ntfy (push).
- **RAG/Embeddings**: `rag_vector.py` (ChromaDB, hybrid 70% vector + 30% keyword,
  sentence-aware chunking); `embedding_lanes.py` (custom HTTP `EMBEDDING_URL` lane +
  local FastEmbed ONNX fallback, owner-scoped dedup); `personal_docs.py` (indexes uploaded
  files, optional markitdown for office formats); `memory_vector.py` (separate ChromaDB
  collection). Degrades to keyword search if ChromaDB/embeddings unavailable.
- **Cookbook serving** (`cookbook_serve_lifecycle.py`): downloads HF models, launches a serve
  engine in a **tmux** session (local or remote SSH), auto-registers the endpoint, kills it on
  manual stop or scheduled window expiry (60s lifecycle loop) and removes its endpoint.
- **Deep Research** (`deep_research.py`, `research_handler.py`): plan → iterative
  (query→search→fetch→extract→synthesize→stop-decision) → cited Markdown report saved to
  `data/deep_research/`; task registry survives reloads/cancel.
- **MCP** (`mcp_manager.py`, `builtin_mcp.py`): 4 built-in stdio servers (memory, rag, email,
  image_gen) + optional NPX Playwright browser MCP; user MCP servers added at runtime; tool
  schemas sanitized; read-only vs write classified by verb for plan mode.
- **Task scheduler** (`task_scheduler.py`): cron/event tasks run as small agents; shared
  singleflight TTL cache dedupes expensive fetches; non-admin tasks get shell tools stripped.
- **Webhooks** (`webhook_manager.py`): outgoing events (session.created, chat.completed,
  chat.message, test) HMAC-SHA256 signed; blocks private-network targets by default.
- **CalDAV sync** (`caldav_sync.py`): one-way pull (90d back / 1yr fwd) into SQLite; rejects
  private IPs unless overridden.
- **Companion** (`companion/`): LAN discovery + admin-minted "chat"-scoped pairing tokens
  (QR) for mobile; read-only model/info endpoints; CSRF-safe (SameSite=Lax, mint on POST).
- **STT/TTS**: browser / local (faster-whisper, Kokoro-82M) / OpenAI-compatible; TTS cache
  keyed by hash. **YouTube**: transcript API + yt-dlp comments, injected as untrusted context.
- **Integrations** (`integrations.py`): presets for Miniflux, Gitea, Linkding, Home Assistant,
  ntfy, etc. (auth type + example endpoint for the agent).

---

## 9. Frontend (static/)

Vanilla-JS **single-page app**: `index.html` (loads ~35 script tags) + `app.js` orchestrator
+ ~87 modules in `static/js/` (8 subdirs: calendar, color, compare, editor, emailLibrary,
markdown, research, util) + one giant `style.css` (~36k lines). `login.html` is separate;
fetch interceptor redirects to `/login` on 401. Big modules: `document.js` (~9.8k),
`slashCommands.js`, `settings.js`, `emailLibrary.js`, `notes.js`, `chat.js`. Real-time via
SSE. PWA (`manifest.json`, `sw.js`). 12+ themes; modal/window tiling/drag system. Frontend
modularization is acknowledged debt.

---

## 10. Deployment (Dockerfile, docker-compose.yml, entrypoint.sh)

- **Compose services**: `odysseus` (the app, uvicorn on 7000), `chromadb` (8100→8000),
  `searxng` (pinned tag, healthchecked, 8080 loopback), `ntfy` (8091). Volumes for data/logs/
  ssh/huggingface/.local; Docker socket mounted so Cookbook can `docker exec` sibling
  containers. GPU overlays: `docker/gpu.nvidia.yml`, `docker/gpu.amd.yml`.
- **Image**: python:3.14-slim + build-essential, cmake, git, node/npm (browser MCP), tmux
  (cookbook), openssh-client (remote serve), gosu, libgl/libmagic. Builds patched
  Real-ESRGAN wheels in a first stage.
- **entrypoint.sh**: drops root to `PUID:PGID` (default 1000) via gosu, repairs bind-mount
  ownership, plumbs the docker-socket group, sets CUDA_HOME/vLLM flags, runs idempotent
  `setup.py` (creates first admin — password printed in logs).
- **Native/other launchers**: `launcher.py`, `start-macos.sh`, `launch-windows.ps1`,
  `build-macos-app.sh`, `build-windows-portable.ps1`, `odysseus-ui.service` (systemd).
- **Config**: `.env` (see `.env.example`) — LLM hosts, SearXNG/ChromaDB, DB URL, AUTH_ENABLED,
  LOCALHOST_BYPASS, SECURE_COOKIES, ALLOWED_ORIGINS, embedding config, upload size caps,
  in-process poller/task gates, GPU compose selection.

---

## 11. Key Design Patterns / Mental Model

1. **Treat it like an admin console** — security boundary is "trusted users on a private LAN,"
   not the public internet. Keep AUTH on; don't expose raw model/service ports.
2. **Untrusted-context everywhere** — every external surface (web, email, fetched pages,
   memories, skills, tool output) is wrapped as data, never injected as system instructions.
3. **RAG tool selection** — most turns load only the top-K relevant tools, not all ~200.
4. **Owner-scoping** — multi-tenant isolation via `owner` columns on nearly all user data.
5. **Graceful degradation** — ChromaDB/embeddings/SearXNG/email optional; fall back to
   keyword search, local ONNX embeddings, browser STT/TTS, etc.
6. **Atomic writes** for JSON state; **lazy singletons** + threadpool offload for blocking work
   (search, embeddings, whisper) to keep the FastAPI loop free.
7. **Soft limits** — context budget and agent rounds are advisory, with per-tool timeouts and a
   45s request hard cap for non-streaming routes.

---

## 12. Where To Look First

- Add an endpoint → `routes/<domain>_routes.py` (`setup_*_routes` factory) + wire in `app.py`.
- Change agent behavior → `src/agent_loop.py`, tools in `src/agent_tools/` & `src/tools/`,
  schemas in `src/tool_schemas.py`, selection in `src/tool_index.py`.
- LLM provider quirks → `src/llm_core.py`, model lookup `src/ai_interaction.py` /
  `src/model_discovery.py` / `src/endpoint_resolver.py`.
- Data shape → `core/database.py`. Auth/roles → `core/auth.py` + `src/tool_security.py`.
- Security rules of the codebase → `THREAT_MODEL.md`. Structure/refactor map →
  `specs/architecture-runtime-inventory.md`. Setup → `docs/setup.md`.
