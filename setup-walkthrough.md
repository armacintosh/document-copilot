# Setup walkthrough

Full path from an empty checkout to a working local app and a deployed Railway app. Written for a session where **you** do account creation and dashboard clicks (Supabase, Railway, OpenAI signup), and **Claude** runs every CLI command.

Each step says what to do, why it exists, and which files it touches — so if something breaks later you know where to look.

---

## Phase 0 — Local toolchain

**What:** Install `uv` (Python/backend package manager) and `pnpm` (frontend package manager).

**Why:** The backend is FastAPI managed with `uv` (locked deps, no manual venv juggling). The frontend is a Vite/React SPA managed with `pnpm` (the repo's `AGENTS.md` requires pnpm — not npm/yarn — for a consistent lockfile).

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
corepack enable && corepack prepare pnpm@latest --activate
```

**Related files:** `backend/pyproject.toml`, `backend/uv.lock`, `frontend/package.json`, `frontend/pnpm-lock.yaml`, `AGENTS.md`.

**You do:** nothing — this is a one-time machine setup, Claude runs it and confirms versions (`uv --version`, `pnpm --version`).

---

## Phase 1 — Accounts (you do this)

Three accounts, all free tier to start. Official docs linked so you can double check anything below.

### 1. Supabase — [supabase.com](https://supabase.com) · [docs](https://supabase.com/docs/guides/getting-started)

1. Go to [supabase.com](https://supabase.com) and click **Start your project**.
2. Sign up with GitHub (simplest — it also auto-creates a personal organization) or email.
3. If you used email, confirm it via the email Supabase sends you.
4. You land on the [dashboard](https://supabase.com/dashboard/organizations) — don't create a project yet, that's Phase 2.

### 2. OpenAI — [platform.openai.com](https://platform.openai.com) · [quickstart](https://platform.openai.com/docs/quickstart)

1. Go to [platform.openai.com](https://platform.openai.com/signup) and sign up (this is separate from a regular ChatGPT login — it's the developer/API platform).
2. Add a payment method under **Settings → Billing** ([platform.openai.com/settings/organization/billing](https://platform.openai.com/settings/organization/billing)). The API is pay-as-you-go and won't run without billing set up, even for small usage.
3. Go to [platform.openai.com/api-keys](https://platform.openai.com/api-keys) → **Create new secret key**. Name it something like `document-copilot`. Copy the key immediately — OpenAI only shows it once.

### 3. Railway — [railway.app](https://railway.app) · [docs](https://docs.railway.com)

1. Go to [railway.app](https://railway.app) and sign up with GitHub (required for the GitHub-deploy flow in Phase 7 — using GitHub login here saves a separate "connect account" step later).
2. Authorize Railway's GitHub App when prompted. You can scope it to just the `document-copilot` repo instead of all repos.

**Why these three and nothing else:** the stack is deliberately Supabase (DB+auth) + Railway (hosting) + OpenAI (LLM) — see the Stack table in `README.md`. No Railway Postgres, no separate auth provider, no other LLM vendor.

**You do:** all of the above. Nothing to hand Claude yet — just have the OpenAI secret key saved somewhere for Phase 3.

---

## Phase 2 — Create the Supabase project (you do this)

Docs: [Getting started](https://supabase.com/docs/guides/getting-started) · [API keys](https://supabase.com/docs/guides/api/api-keys) · [Connecting to Postgres](https://supabase.com/docs/guides/database/connecting-to-postgres) · [Password-based auth](https://supabase.com/docs/guides/auth/auth-email)

### 2a. Create the project

1. Go to [supabase.com/dashboard/new](https://supabase.com/dashboard/new).
2. Pick your organization (created automatically on signup).
3. **Name**: `CORA`.
4. **Database Password**: click **Generate a password** or set your own — either way, **save it now** in a password manager or note. You need it for the connection string in step 2c and it is not shown again after project creation.
5. **Region**: pick whichever is closest to you (or to Railway's default region, `us-west1`/Oregon, if you want lower latency between the two — not critical for local dev).
6. Leave the plan on **Free**.
7. Click **Create new project**. Wait 1–2 minutes for the status badge to go from "Setting up project" to healthy/green.

### 2b. Collect the API keys

1. Open **Project Settings → API Keys** ([direct link once project exists: `/project/_/settings/api-keys`](https://supabase.com/dashboard/project/_/settings/api-keys)).
2. Copy the **Project URL** (shown at the top of this page, format `https://supabase.com/dashboard/project/mdokdfcvxffnjdrjwzhl`).
3. Supabase now shows two key systems on this page — use the **legacy** ones, since that's what this app's env vars are named for:
   - **`anon` `public`** key (a long JWT string) → this is `SUPABASE_ANON_KEY` / `VITE_SUPABASE_ANON_KEY`.
   - **`service_role` `secret`** key (also a JWT) → this is `SUPABASE_SERVICE_ROLE_KEY`. If the page defaults to showing only the newer `sb_publishable_...` / `sb_secret_...` keys, look for a "Legacy API keys" tab or toggle on the same page — the `anon`/`service_role` JWTs are still there and still fully supported.
   - Never put the `service_role` key anywhere in `frontend/` — it bypasses row-level security entirely.

### 2c. Get the direct database connection string

1. On the project dashboard, click the **Connect** button (top of the page) — or go directly to `/project/_?showConnect=true`.
2. In the connection dialog, make sure the method is set to **Direct connection** (not "Session pooler" or "Transaction pooler"). Alembic needs a direct/session-style Postgres connection, not the pooled one.
3. Copy the connection string — format `postgresql://postgres:[YOUR-PASSWORD]@db.<ref>.supabase.co:5432/postgres`.
4. Replace `[YOUR-PASSWORD]` with the database password from step 2a. If the password has special characters (`@`, `:`, `/`, `#`, etc.), URL-encode them.

### 2d. Auth settings

1. Go to **Authentication → Providers** ([`/project/_/auth/providers`](https://supabase.com/dashboard/project/_/auth/providers)). Leave **Email** enabled — it's the only auth method this app uses, no Google/SSO.
2. On the same Email provider row/panel, find **Confirm email** and turn it **off** for now, so local signups don't need real inbox access. [Docs](https://supabase.com/docs/guides/auth/auth-email#enabling-email-and-password-based-authentication) confirm this is a per-project toggle on this exact page. Turn it back on before anything resembling real production use.

**Why:** Supabase is Postgres + Auth in one hosted service. The app never creates schema through the dashboard — Alembic (Phase 4) owns that, so the dashboard's only job here is issuing credentials and turning on email auth. See `docs/guides/supabase-setup.md` for this repo's own reference version of these steps.

**Related files:** `docs/guides/supabase-setup.md`, `backend/.env.example`, `frontend/.env.example`.

**You do:** all of the above, then hand Claude four values: Project URL, `anon` key, `service_role` key, direct DB connection string (with your DB password filled in).

---

## Phase 3 — Local env files (Claude runs this)

```bash
cd backend  && cp .env.example .env
cd frontend && cp .env.example .env
```

Claude fills in, using the values you handed over in Phase 2 plus your OpenAI key from Phase 1:

`backend/.env`:
- `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`
- `DATABASE_URL` — the **direct** connection string, not the pooler
- `OPENAI_API_KEY`
- `ALLOWED_ORIGINS=http://localhost:5173` (leave as-is for local dev)

`frontend/.env`:
- `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` (same anon key — never the service_role key, it must never reach the browser)
- `VITE_API_BASE_URL=http://localhost:8000` (leave as-is for local dev)

**Why the split:** `backend/.env` holds secrets (service_role key, DB password) that only the server process reads. `frontend/.env` only holds values that are safe to ship inside a browser bundle — `VITE_*` vars get baked into the built JS at compile time, so nothing secret belongs there.

**Related files:** `backend/.env.example`, `frontend/.env.example`.

---

## Phase 4 — Install deps and create the database schema (Claude runs this)

```bash
cd backend
uv sync
uv run alembic upgrade head

cd ../frontend
pnpm install
```

**Why:** `uv sync` installs backend deps from the lockfile. `alembic upgrade head` is what actually builds the database — it creates the `pgvector` extension, source-document and chunk tables, embedding columns, generated full-text-search columns, HNSW/GIN indexes, chat and citation tables, and row-level-security policies. This is the only supported way schema gets created — nothing should ever be hand-built in the Supabase table editor.

**Related files:** `backend/alembic.ini`, `backend/alembic/versions/*`, `docs/guides/backend-setup.md`.

---

## Phase 5 — Run it locally and sanity check (Claude runs this)

Two processes:

```bash
cd backend  && uv run uvicorn app.main:app --reload
cd frontend && pnpm dev
```

Check `http://localhost:8000/health` returns `{"status":"ok"}` (route defined in `backend/app/main.py`). Open `http://localhost:5173`, sign up with an email/password (email confirmation is off from Phase 2 step 5), confirm the app loads and you can send a chat message — it'll say there's no data yet, which is expected before Phase 6.

**Why check `/health` first:** it isolates "is the backend up and can it reach Supabase" from "does the frontend/auth flow work," so a failure points at the right layer.

---

## Phase 6 — Sample data (optional, Claude runs this)

Gives the chatbot something real to answer questions about: 10-K filings for AAPL/MSFT/NVDA/AMZN/GOOGL from SEC EDGAR.

```bash
uv run data/download.py            # downloads filings + writes manifest.json
uv run data/convert_to_markdown.py # HTML -> Markdown

cd backend
uv sync --extra ingest
uv run python -m ingest.load_source_documents   # loads filing metadata into Supabase
uv run python -m ingest.chunk_and_embed --all    # chunks + calls OpenAI embeddings, costs a little
```

Before running `data/download.py`, edit the `USER_AGENT` constant at the top of the file — SEC EDGAR requires a real identifying string (name + contact) or it will reject requests.

**Why ingest is a separate extra:** `docling` (used for parsing) pulls large ML dependencies. Keeping it behind `uv sync --extra ingest` keeps the deployed API image small — see the "Lessons from the first deploy" section in `docs/guides/railway-deployment.md`.

**Related files:** `data/download.py`, `data/convert_to_markdown.py`, `backend/ingest/load_source_documents.py`, `backend/ingest/chunk_and_embed.py`.

**Re-running later:** `load_source_documents` skips existing rows by default; `chunk_and_embed --all` skips filings that already have chunks. To force-refresh one filing after a chunking-logic change: `uv run python -m ingest.chunk_and_embed --accession <accession-number> --force`.

---

## Phase 7 — Railway project + backend service (you create it, Claude configures/deploys it)

Docs: [CLI](https://docs.railway.com/guides/cli) · [GitHub autodeploys](https://docs.railway.com/guides/github-autodeploys) · [Variables](https://docs.railway.com/guides/variables) · [Public networking](https://docs.railway.com/guides/public-networking)

### 7a. Create the project (you do this, in the Railway dashboard)

1. Go to [railway.app/new](https://railway.app/new) → **Deploy from GitHub repo**.
2. If prompted, install/configure the Railway GitHub App and grant it access to the `document-copilot` repo.
3. Select `document-copilot`. Railway creates a project with one service pointed at repo root — rename that service to `document-copilot-backend` (service **Settings → Service Name**).

### 7b. Install and authenticate the CLI (Claude runs this, you approve in browser)

One-step install with agent support (macOS/Linux/WSL):
```bash
bash <(curl -fsSL cli.new)
```
Or via Homebrew: `brew install railway`. Or via npm (needs Node 16+): `npm i -g @railway/cli`.

```bash
railway login     # opens a browser tab — you click "Authorize" there
railway link      # interactive picker: choose the "document-copilot" project, then the production environment
```

### 7c. Configure the backend service settings

Claude sets these via CLI where possible; anything CLI can't reach, you set once in the dashboard (Settings tab of `document-copilot-backend`):
- **Source → Root Directory:** `/backend`
- **Deploy → Healthcheck Path:** `/health`
- **Deploy → Build/Start commands:** leave blank — Railway detects and uses `backend/Dockerfile`.
- **Deploy → Pre-deploy command:** `uv run alembic upgrade head` — applies schema migrations to the production Supabase DB on every deploy, same job Phase 4 did locally. ([Pre-deploy command docs](https://docs.railway.com/guides/pre-deploy-command))

### 7d. Set variables and deploy

```bash
railway variable set \
  SUPABASE_URL=https://<ref>.supabase.co \
  SUPABASE_ANON_KEY=<anon key> \
  DATABASE_URL=postgresql://postgres:<password>@db.<ref>.supabase.co:5432/postgres \
  ALLOWED_ORIGINS=http://localhost:5173 \
  --service document-copilot-backend --skip-deploys

printf "%s" "$SUPABASE_SERVICE_ROLE_KEY" | railway variable set SUPABASE_SERVICE_ROLE_KEY \
  --stdin --service document-copilot-backend --skip-deploys
printf "%s" "$OPENAI_API_KEY" | railway variable set OPENAI_API_KEY \
  --stdin --service document-copilot-backend --skip-deploys
```
(Secrets piped through `--stdin` so they never land in shell history. Same values as `backend/.env` — reuse the same Supabase project or point prod at a second one; your call.)

```bash
railway up ./backend --path-as-root --service document-copilot-backend --detach
```

Then generate a public domain — either `railway domain --service document-copilot-backend --json` from the CLI, or in the dashboard: service **Settings → Networking → Public Networking → Generate Domain**.

Check `https://<backend-domain>/health` returns `{"status":"ok"}`.

**Why not Railway Postgres:** Supabase already provides Postgres + Auth + pgvector as one hosted piece; adding Railway Postgres would split the data layer for no benefit and break the Supabase Auth ↔ RLS policy story the schema depends on.

**Related files:** `backend/Dockerfile`, `docs/guides/railway-deployment.md`.

---

## Phase 8 — Railway frontend service (Claude runs this)

### 8a. Create the service (you do this)

In the same Railway project: **New → GitHub Repo** → select `document-copilot` again. Rename the new service to `document-copilot-frontend`.

### 8b. Configure and deploy (Claude runs this)

- **Source → Root Directory:** `/frontend`
- **Deploy → Healthcheck Path:** `/health`
- Build/start commands: leave blank — uses `frontend/Dockerfile`, which builds the Vite app and serves it via Caddy. The `/health` route is defined ahead of the SPA fallback in `frontend/Caddyfile` deliberately, so Railway's health check gets a plain `ok` response instead of `index.html`.
- Variables — `VITE_*` values get **baked into the JS bundle at build time**, so they must be set *before* the first deploy:

```bash
railway variable set \
  VITE_API_BASE_URL=<backend Railway domain from Phase 7> \
  VITE_SUPABASE_URL=https://<ref>.supabase.co \
  VITE_SUPABASE_ANON_KEY=<anon key> \
  --service document-copilot-frontend --skip-deploys

railway up ./frontend --path-as-root --service document-copilot-frontend --detach
railway domain --service document-copilot-frontend --json
```

Then close the loop on CORS:

```bash
railway variable set ALLOWED_ORIGINS=<frontend Railway domain> --service document-copilot-backend
railway redeploy --service document-copilot-backend --yes
```

**Related files:** `frontend/Dockerfile`, `frontend/Caddyfile`.

---

## Phase 9 — Supabase auth URLs (you do this)

Docs: [Redirect URLs](https://supabase.com/docs/guides/auth/redirect-urls)

1. In Supabase, go to **Authentication → URL Configuration** ([`/project/_/auth/url-configuration`](https://supabase.com/dashboard/project/_/auth/url-configuration)).
2. **Site URL:** set to `https://<frontend Railway domain>`.
3. **Redirect URLs:** click **Add URL**, enter `https://<frontend Railway domain>/*`. The trailing `/*` wildcard matches any single-level path under that domain (e.g. `/auth/callback`) — see the [wildcard rules](https://supabase.com/docs/guides/auth/redirect-urls#use-wildcards-in-redirect-urls) if you need something like `/**` for nested paths.
4. Also keep `http://localhost:5173/*` in the list if you still want local dev auth to keep working.
5. Save.

**Why:** Supabase Auth redirects (magic links, email confirmations) only work for URLs on this allowlist — without it, auth flows on the deployed frontend will fail or redirect to the wrong place.

---

## Phase 10 — Final check (Claude verifies, you eyeball the UI)

```text
https://<backend-domain>/health   -> {"status":"ok"}
https://<frontend-domain>/health  -> ok
```

Then open the frontend URL yourself, sign up, send a chat question, confirm you get a sourced/cited answer (assuming Phase 6 ran against this Supabase project).

**Why this order:** health checks confirm both containers are up and wired to the right env before you spend time on the human-facing flow — cheaper to catch a bad `DATABASE_URL` at `/health` than three clicks deep in a broken signup form.

---

## Reference docs already in this repo

These are the longer, more exhaustive versions of the phases above — worth opening if a step here is ambiguous:

- `docs/guides/supabase-setup.md` — Phase 2 in full
- `docs/guides/backend-setup.md` — Phase 3–4 backend detail
- `docs/guides/frontend-setup.md` — Phase 3–4 frontend detail
- `docs/guides/railway-deployment.md` — Phase 7–9 in full, including the "Option A: Railway UI" fully-manual path and a "Lessons from the first deploy" section worth reading before you deploy (PORT handling, image size, Caddy health route ordering)
- `docs/architecture-guide.md` — how the pieces fit together once it's running (retrieval, grounding, chat flow)
- `AGENTS.md` — coding/tooling conventions for this repo

## Official docs (current as of July 2026)

- Supabase: [Getting started](https://supabase.com/docs/guides/getting-started) · [API keys](https://supabase.com/docs/guides/api/api-keys) · [Connecting to Postgres](https://supabase.com/docs/guides/database/connecting-to-postgres) · [Password-based auth](https://supabase.com/docs/guides/auth/auth-email) · [Redirect URLs](https://supabase.com/docs/guides/auth/redirect-urls)
- Railway: [CLI](https://docs.railway.com/guides/cli) · [GitHub autodeploys](https://docs.railway.com/guides/github-autodeploys) · [Variables](https://docs.railway.com/guides/variables) · [Public networking](https://docs.railway.com/guides/public-networking) · [Pre-deploy command](https://docs.railway.com/guides/pre-deploy-command)
- OpenAI: [Quickstart](https://platform.openai.com/docs/quickstart) · [API keys](https://platform.openai.com/api-keys) · [Billing](https://platform.openai.com/settings/organization/billing)

**Note on Supabase API keys:** Supabase recently introduced a new key format (`sb_publishable_...` / `sb_secret_...`) alongside the legacy `anon`/`service_role` JWT keys. Both work simultaneously and creating new ones doesn't revoke the old ones. This app's env vars (`SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`) expect the **legacy JWT keys** — grab those specifically from Settings → API Keys, not the new `sb_`-prefixed ones.
