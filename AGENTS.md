# AGENTS.md — working on infinall-bridge

Guidance for any AI agent (or human) maintaining this bridge. Read this before
touching code, config, or the production service.

## What this is

A single-file FastAPI bridge (`app.py`) that translates OpenAI-shaped chat
requests into Infinall Chat's native flow (multipart POST → `run_id` → SSE
event stream) and back. It holds an **account pool** (`accounts.json`,
migrated once from a legacy single `credential.json`) and serves
on `127.0.0.1:18612`. In production it sits behind a router as a custom node
(prefix `inf`).

## Hard rules

1. **Credentials never enter this repo, a log line, or a chat message.**
   `config.json` (bridge key), `credential.json` (the account's
   `refresh_token` cookie), `accounts.json` (the pool) and `proxies.json`
   stay on the host at mode `600`, gitignored. Refer to them by path only.
   If a task seems to require printing a credential value, the task is
   wrong — find another way.
2. **The refresh token rotates on use — persistence is sacred.** Every
   `/api/v1/auth/refresh` exchange returns a new `refresh_token` cookie and
   the bridge writes it back immediately — to `accounts.json` for pool
   accounts, to `credential.json` for the legacy single-account path.
   Never run a second copy of the bridge against the same `accounts.json` /
   `credential.json`, never copy an old file over a newer one, and never
   "test the refresh by hand" outside the bridge — you can strand the
   account (the previous token only has a short grace window).
3. **Localhost only.** The service binds `127.0.0.1`. Do not change the bind,
   add CORS, or expose it publicly. Callers go through the router.
4. **Verification standard: the served `model` field.** A model counts as
   working only when a chat completion through the *router* returns HTTP 200
   **and** the response `model` equals the requested upstream id. A 200
   alone proves nothing (this platform silently degrades unknown ids to
   Opus, and fallback chains can substitute models — the bridge forwards the
   platform's routed-model report precisely so this check stays meaningful).
5. **No router/combo surgery without an explicit owner order.** Pairing the
   node, registering models, and wiring combos are separate decisions. A
   bridge change does not authorize catalog changes.
6. **The chat handler must stay a plain `def` — never `async def`.** All
   upstream I/O in this bridge is blocking (urllib + SSE reads that can run
   100+ seconds). Inside an `async def` handler that freezes the event loop:
   every other request — including `/healthz` — queues behind one slow chat
   until clients time out. As a sync `def`, Starlette runs the handler in the
   threadpool and requests proceed in parallel. This bug shipped once
   (2026-11-29) and took the bridge down under member load; the fix is commit
   `56c7252`. Do not "modernize" it back.
7. **Management APIs need the bridge key — or the panel session cookie.**
   Every `/api/*` route calls `check_key(req)`, which accepts
   `Authorization: Bearer <bridge_key>` or the HttpOnly SameSite=Strict
   `bridge_session` cookie the server sets when it serves a panel page
   (in-memory token, fresh on every start, never written to disk). The
   panel therefore opens with no key prompt; `/v1/*` and any other client
   still need the Bearer key. A stored key in `localStorage` is only a
   fallback for a stale page after a restart.
   `GET /api/settings` returns only `bridge_key_set` + a masked preview,
   and `POST /api/settings` with an empty key keeps the current key instead
   of blanking it. The full key is available on demand only, via
   `GET /api/settings/key` (same auth), for the Settings page's
   "Hiện key đầy đủ" button — localhost only, and the panel already
   exports refresh tokens, so this adds no new trust boundary.

## Architecture in 60 seconds

- `app.py` — everything: config load, token refresh thread/lock, SSE
  translation, `/healthz`, `/readyz`, `/v1/models`,
  `/v1/chat/completions` (stream + non-stream), plus the account pool,
  proxies and settings under `/api/*` with the `static/` UI.
  `_load_refresh` accepts both the list shape
  (`cookies: [{name, value, …}]`, as written by `_save_refresh` and
  `credential.example.json`) and the legacy dict shape
  (`cookies: {refresh_token: "<value>"}`).
- Upstream base: `https://app.infinall.ai/api/v1`
  - `POST /auth/identify` — `{"email"}` → `{"sessionId", "channel",
    "maskedTarget", "expiresAt"}` (code valid 10 min)
  - `POST /auth/verify` — `{"sessionId", "code"}` (6 digits, no `email`
    field) → tokens; wrong code is `OTP_INVALID`, unknown/expired
    session is `OTP_EXPIRED`. The bridge extracts the refresh token
    from the body (`refreshToken`/`refresh_token`, any nesting) or a
    `Set-Cookie: refresh_token=...` header, because the success shape
    was never observed live.
  - `POST /auth/refresh` — cookie → 15-min access token (+ rotated cookie)
  - `POST /chat/api/chat` — multipart → `run_id`
  - `GET /chat/api/runs/<id>/events` — SSE; the `{"type":"model", …}` event
    names the model that actually served
  - `GET /chat/api/models` — upstream catalog source of truth
- Config: `config.json` → `{bridge_key, credential_path, port}`.
  `config.json` auto-creates on first run, but `credential.json` cannot:
  it holds a real Infinall `refresh_token`, which only comes from a login.
  Chat auth (`get_token()`) uses the pool (`accounts.json`, round-robin
  over enabled accounts, rotated token written back to that pool account)
  when `credential.json` is absent, and the legacy single file when it is
  present. A fresh folder with no account raises "no account yet - add
  one in the panel" instead of "credential file not found".
- Tool calls are a **prompt-level shim** (`build_tool_preamble` /
  `parse_tool_calls` in `app.py`): the upstream has NO native client-tool
  channel (a multipart `tools` field is silently ignored — probed
  2026-12-01). Do not go looking for one; extend the shim instead. The
  preamble carries the owner's standing note that this traffic no longer
  runs on Infinall, whose platform restricted tool calling.
- Model list is a constant in `app.py` (`MODELS`) — keep it in sync with the
  upstream catalog and with the router's registered custom models.

## Common tasks

**Add a model**
1. Confirm the id exists in `GET /api/v1/chat/api/models` upstream.
2. Add it to `MODELS` in `app.py`; restart the service.
3. Register the same id as a custom model on the router node.
4. Verify per rule 4 (router call, served model exact). Only then call it
   done.

**Swap / add an account**
1. Sign up (email + OTP; a fresh address per account is mandatory).
2. Add it in the UI (`/` → **+ Add** → **Email + OTP**: send code, enter
   the 6-digit code, verify) or via `POST /api/auth/identify` +
   `POST /api/auth/verify` with `Bearer <bridge_key>` — it lands in
   `accounts.json` (mode `600`). The legacy single `credential.json` is
   only migrated once into the pool on first boot, when `accounts.json`
   does not exist yet. Paste-token import (`POST /api/accounts`) still
   works as before.
3. `GET /readyz` must report ready before routing traffic to it. (A pool
   account can also be checked with `POST /api/accounts/{id}/refresh`.)

**Restart safely**
`systemctl restart infinall-bridge` — the service re-reads `credential.json`
on boot; the persisted rotation survives restarts. Check `/healthz` and
`/readyz` afterwards, then one router probe.

**Diagnose a failure**
- `/readyz` not ready → credential file missing/stale; check the journal for
  refresh errors before assuming the account died.
- Router 4xx "unknown model" → the id is not in `MODELS` or not registered
  on the node (remember: upstream never says this — the bridge does).
- Sudden 503s on one model → known platform behavior (per-model windows,
  ~15 min). Wait and re-probe before changing anything.
- Everything 401 from upstream → the refresh chain broke; the fix is a fresh
  signup session, not code changes.

## Testing checklist (before claiming any change works)

- [ ] `GET /healthz` → ok, `GET /readyz` → ready
- [ ] `GET /v1/models` lists exactly the intended ids
- [ ] Router chat call per changed model → 200 + served `model` exact
- [ ] One streaming call → proper OpenAI chunk stream
- [ ] One `tools` request → `tool_calls` with `finish_reason: "tool_calls"`, and a follow-up carrying the tool result answers from it
- [ ] `credential.json` mtime updated after a refresh (rotation persisted)
- [ ] `git status` shows no `config.json` / `credential.json` /
      `accounts.json` / `proxies.json` staged — ever
- [ ] Management APIs return 401 without `Bearer <bridge_key>` and
      without the panel session cookie; `GET
      /api/settings` shows only a masked preview, never the full key
- [ ] Email + OTP: `POST /api/auth/identify` with an invalid email
      returns 400; with a real email it returns a `sessionId` and the
      code is in that inbox. `POST /api/auth/verify` with a fake
      `sessionId` returns `OTP_EXPIRED`; with a real session and a wrong
      code it returns `OTP_INVALID` (do not burn the 10 wrong attempts
      on a real account just to test — one wrong probe is enough)

## Known quirks (do not "fix" these blindly)

- **Fallback chains are the platform's design**, including cross-provider
  ones. Transparency (forwarding the routed model) is our mitigation — do
  not suppress it.
- **Unknown ids degrade to Opus upstream.** The bridge's own model check is
  the only thing standing between a typo and a silently wrong answer.
- **Identity probes are meaningless** — the platform injects a system prompt
  that makes every model claim to be "Infinall Chat by OriMind". Judge models
  by behavior and metadata, never by self-report.
- **Promo economics expire.** The 0-credit Black Friday window ends
  2026-11-30; afterwards each account has 1,000 credits/month. Any capacity
  plan written during the promo is wrong by default.
