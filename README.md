# Vera AI (Vera 2.0): Deterministic Context Orchestration & LLM Judge API

**GitHub Repository:** [https://github.com/ayushbhardwaj552/Vera-AI](https://github.com/ayushbhardwaj552/Vera-AI)  
**Live Deployment (Render):** [https://vera-ai-bbob.onrender.com](https://vera-ai-bbob.onrender.com)

Vera AI is a FastAPI-based backend and interactive WhatsApp simulator built for the **magicpin AI Challenge**. It ingests versioned business, customer, category, and trigger contexts, composes concise WhatsApp outreach actions via a deterministic-first template router with an LLM fallback, and routes inbound replies through a rule-based conversation guard.

---

## 1. Challenge Problem Statement

> **Note on assignment documentation:** The original external challenge specification document is not present in this repository. The problem statement, API contract, and evaluation workflows documented below are derived strictly from the implemented source code, Pydantic schemas, static datasets, and evaluation scripts in this project.

Local SMB merchants (dentists, restaurants, salons, gyms, and pharmacies) need timely, context-grounded WhatsApp outreach—both **proactively** (driven by business metrics, research/compliance digests, festivals, review trends, or customer recall triggers) and **reactively** (responding to merchant or customer replies).

To pass an automated judge harness reliably, the service must:

1. Ingest out-of-order or repeated context updates idempotently (`POST /v1/context`), rejecting stale versions with `409 Conflict`.
2. Evaluate triggers (`POST /v1/tick`) using verified facts from category, merchant, and optional customer contexts without fabricating numbers or offers.
3. Deduplicate outbound triggers via `suppression_key` and enforce a `320`-character WhatsApp body limit.
4. Route inbound replies (`POST /v1/reply`) safely—detecting opt-outs, auto-responder loops, off-topic queries, technical domain questions, and merchant commitments.
5. Support health inspection (`GET /v1/healthz`), runtime metadata (`GET /v1/metadata`), and state reset (`POST /v1/teardown`) within low latency budgets.

---

## 2. Solution Approach & Architecture

Vera 2.0 separates **state ingestion**, **deterministic decisioning**, and **LLM semantic fallback**:

- **Idempotent In-Memory State Store ([`state_store.py`](state_store.py)):** Stores category, merchant, customer, and trigger payloads in Python dictionaries guarded by `asyncio.Lock`, rejecting stale context versions (`version <= current`) with `409 Conflict` and tracking `sent_suppression_keys`.
- **Deterministic-First Composer with LLM Fallback ([`llm_composer.py`](llm_composer.py)):** Checks canonical golden/template paths first for known trigger kinds, and invokes an LLM (`OpenRouter`, `OpenAI`, or `Google Gemini`) only when no template matches (or when `USE_DETERMINISTIC_TEMPLATES` is disabled and a trigger/reply falls through). If an LLM call fails or returns invalid JSON after retries, it falls back to a deterministic contextual message.
- **Zero-LLM Reactive Guard ([`conversation_guard.py`](conversation_guard.py)):** Evaluates incoming `/v1/reply` messages with regex and similarity rules before invoking `LLMComposer`.
- **Output Normalization ([`validator.py`](validator.py)):** Strips generic greeting preambles from LLM output, clamps message bodies to `320` characters while preserving CTAs, and normalizes outbound action fields.
- **Interactive Simulator Dashboard ([`static/index.html`](static/index.html)):** Served at `/` to inspect live state, run the 30 demo pairs (`static/demo_pairs.json`) or 100 expanded pairs (`static/expanded_triggers.json`), simulate multi-turn replies, and test stale-version conflicts.

---

## 3. System Architecture Diagram

```mermaid
flowchart LR
    Client["Judge Harness / Simulator UI"] --> API["FastAPI App (main.py)"]

    API --> Context["POST /v1/context"]
    Context --> ValidateCtx["Pydantic Schema Validation (schemas.py)"]
    ValidateCtx --> Store["AsyncContextStore (state_store.py)"]

    API --> Tick["POST /v1/tick"]
    Tick --> Resolve["Resolve Trigger, Merchant, Category, Customer"]
    Resolve --> Golden["Golden & Deterministic Templates (llm_composer.py)"]
    Golden -- "Matched" --> Validator["ResponseValidator (validator.py)"]
    Golden -- "Unmatched" --> LLM["LLM Fallback (OpenRouter / OpenAI / Gemini)"]
    LLM -- "Valid JSON" --> Validator
    LLM -- "Error / Invalid JSON" --> CtxFallback["Contextual Fallback Action"]
    CtxFallback --> Validator
    Validator --> Suppress["Reserve suppression_key"]

    API --> Reply["POST /v1/reply"]
    Reply --> ConvStore["ConversationStore (state_store.py)"]
    ConvStore --> Guard["ConversationGuard (conversation_guard.py)"]
    Guard -- "Auto-reply / Opt-out / Off-topic / Tech / Commit" --> ReplyOut["send / wait / end"]
    Guard -- "Unmatched (LLM COMPOSE STUB)" --> LLMReply["LLMComposer.generate_action"]
    LLMReply --> ReplyOut

    API --> Health["GET /v1/healthz"]
    API --> Meta["GET /v1/metadata"]
    API --> Teardown["POST /v1/teardown"]
```

---

## 4. Key Features & Implemented Capabilities

- **Versioned Context Ingestion:** Validates `category`, `merchant`, `customer`, and `trigger` payloads with Pydantic v2 (`extra="allow"`) and enforces monotonic version checks (`409 Conflict` on stale pushes).
- **Proactive Trigger Routing:** Resolves trigger -> merchant -> category -> optional customer relationships and sets `send_as` (`"merchant_on_behalf"` when `customer_id` is present, otherwise `"vera"`).
- **Suppression-Key Deduplication:** Prevents duplicate sends for the same `suppression_key` within the active process state.
- **Deterministic Domain Templates:** Covers canonical merchant triggers (`research_digest`, `festival_upcoming`, `review_theme_emerged`, `active_planning_intent`, `gbp_unverified`, `corporate_thali_planning`, `competitor_opened`, `curious_ask_due`, `dormant_with_vera`, `ipl_match_today`, `milestone_reached`, `perf_dip`, `perf_spike`, `regulation_change`, `supply_alert`, `category_seasonal`, `renewal_due`, `cde_opportunity`, `winback_eligible`, `seasonal_perf_dip`) and customer triggers (`recall_due`, `customer_lapsed_soft`, `customer_lapsed_hard`, `appointment_tomorrow`, `trial_followup`, `chronic_refill_due`, `wedding_package_followup`).
- **Multi-Provider LLM Fallback:** Supports `openrouter`, `openai`, and `gemini` (`google-genai`) with JSON-schema enforcement and retry correction prompts.
- **Reactive Conversation Guard:** Handles auto-responder loop detection, hostile opt-outs, off-topic tax/GST/accounting requests, dentist X-ray/AERB technical questions, and explicit merchant commitments without LLM latency.
- **Built-in Web Dashboard & Simulator:** Single-page UI at `/` backed by [`static/demo_pairs.json`](static/demo_pairs.json) (30 pairs) and [`static/expanded_triggers.json`](static/expanded_triggers.json) (100 pairs).

---

## 5. How the System Works (Step-by-Step)

### Proactive Flow (`/v1/context` -> `/v1/tick`)
1. Caller pushes `category`, `merchant`, optional `customer`, and `trigger` objects via `POST /v1/context`.
2. `AsyncContextStore.put_if_newer()` checks whether `version > stored_version` and stores the validated JSON payload under `(scope, context_id)`.
3. Caller sends `POST /v1/tick` with `available_triggers`.
4. `main.py` iterates over up to `20` trigger IDs (`body.available_triggers[:20]`), resolves `trigger`, `merchant`, `category` (looked up by `context_id == merchant["category_slug"]`), and optional `customer`.
5. `LLMComposer.generate_action()` runs:
   - First checks `_golden_action()` (which includes `_template_action()`).
   - If `USE_DETERMINISTIC_TEMPLATES` is truthy (`1`/`true`/`yes`), checks `_deterministic_action()`.
   - Otherwise serializes `composition_brief` + `raw_context` and calls `_call_llm()` up to `max_retries + 1` (`3`) times.
   - If the LLM raises an error (e.g., missing API key, network failure) or returns invalid JSON on all attempts, returns `_contextual_fallback_action()`.
6. `main.py` injects `conversation_id`, `merchant_id`, `customer_id`, `send_as`, `trigger_id`, and `suppression_key`, normalizes via `ResponseValidator.normalize_action()`, reserves `suppression_key`, and appends the action to `{"actions": [...]}`.

### Reactive Flow (`/v1/reply`)
1. Caller sends `POST /v1/reply` with `conversation_id`, `from_role`, `message`, `received_at`, `turn_number`, and optional `merchant_id` / `customer_id`.
2. `ConversationStore.append_turn()` appends the turn to in-memory `conversations[conversation_id]`.
3. `ConversationGuard.route()` evaluates deterministic rules in priority order (see Section 7).
4. If `ConversationGuard` returns a concrete response (`body != "[LLM COMPOSE STUB]"`), `ResponseValidator.normalize_action()` returns it immediately.
5. Otherwise, `main.py` verifies `merchant_id`, `merchant`, and `category` exist (returning `{"action": "wait", "wait_seconds": 300, "rationale": "LLM timeout fallback."}` if missing) and calls `LLMComposer.generate_action(category, merchant, {}, None, history)`.

---

## 6. LLM Integration & Model Details

`LLMComposer` ([`llm_composer.py`](llm_composer.py)) only invokes an external LLM when no deterministic/golden template matches:

| `LLM_PROVIDER` Value | SDK Used | Default Model | API Key Env Var Checked | Endpoint / Base URL |
| :--- | :--- | :--- | :--- | :--- |
| `openrouter` | `openai` (`AsyncOpenAI`) | `deepseek/deepseek-chat-v3` | `OPENROUTER_API_KEY` (fallback: `OPENAI_API_KEY`) | `https://openrouter.ai/api/v1` |
| `openai` | `openai` (`AsyncOpenAI`) | `gpt-4o` (or `deepseek/deepseek-chat-v3` if `OPENAI_BASE_URL` contains `openrouter.ai`) | `OPENAI_API_KEY` | `OPENAI_BASE_URL` (default `https://api.openai.com/v1`) |
| `gemini` / `google` / `google-genai` *(code default if unset)* | `google-genai` (`genai.Client`) | `gemini-3.1-flash-lite` | `GEMINI_API_KEY` (fallback: `GOOGLE_API_KEY`) | Google GenAI default |

- **Live Render configuration:** `GET /v1/metadata` on `https://vera-ai-bbob.onrender.com` reports `"model": "deepseek/deepseek-chat-v3 via openrouter"`.
- **Startup vs. runtime key behavior:** API keys are **not** required to start FastAPI or serve deterministic triggers; keys are read lazily when `_call_gemini()` or `_call_openai()` executes. If a key is missing or an API call fails, `generate_action()` catches the exception and returns `_contextual_fallback_action()`.
- **Important distinction:** Most of the 30 canonical challenge pairs (and `submission.jsonl`) are handled by deterministic templates in `_golden_action()` / `_template_action()` rather than live LLM calls. Only un-templated triggers or unmatched `/v1/reply` messages call the LLM.

---

## 7. Conversation Guard & Decision-Making Logic

`ConversationGuard.route()` ([`conversation_guard.py`](conversation_guard.py)) executes in the following exact order:

1. **Auto-Reply & Loop Detection (`_merchant_auto_reply_count`):**
   - Matches `CANNED_AUTO_REPLY_RE` (e.g., `"thank you for contacting"`, `"out of office"`, `"automated reply"`) or `SequenceMatcher` similarity `> 0.85` against the merchant's previous message (`merchant_auto_replies[merchant_id]`).
   - Count `1`: `action: "send"` — asks the human when they are back.
   - Count `2`: `action: "wait"`, `wait_seconds: 14400` — backs off for 4 hours.
   - Count `>= 3`: `action: "end"` — terminates the loop.
2. **Hostile / Opt-Out Detection (`HOSTILE_OPT_OUT_RE`):** Matches `\b(stop|spam|useless|don'?t message|unsubscribe|not interested)\b` -> `action: "end"`.
3. **Off-Topic Boundary (`OFF_TOPIC_RE`):** Matches `\b(gst|tax|loan|filing|ca|accountant)\b` -> `action: "end"`.
4. **Dental Technical Follow-Up (`_technical_followup`):** If `category_slug == "dentists"` and `DENTAL_TECH_RE` matches (`x-ray`, `d-speed`, `aerb`, `radiation`, `opg`, `cbct`, etc.), returns a clinic-specific `send` action referencing clinic `calls` and `directions`.
5. **Commitment Detection (`COMMITMENT_RE`):** Matches `\b(yes|let'?s do it|go ahead|send it|sure|confirm)\b`, sets `intent_actioned = True`, and returns `action: "send"` asking to confirm sending.
6. **Pass-Through to LLM Composer:** Returns `body: "[LLM COMPOSE STUB]"`, which `main.py` intercepts and routes to `LLMComposer.generate_action()`.

---

## 8. Context Management & State Handling

All runtime state lives in module-level dictionaries in [`state_store.py`](state_store.py):

- `contexts: dict[tuple[str, str], dict]` — Protected by `AsyncContextStore._lock` (`asyncio.Lock`), keyed by `(scope, context_id)`.
- `sent_suppression_keys: set[str]` — Deduplicates `/v1/tick` actions; empty suppression keys are never blocked.
- `conversations: dict[str, list[dict]]` — Protected by `ConversationStore._lock`, keyed by `conversation_id`.
- `merchant_auto_replies: dict[str, dict]` — Tracks `{last_msg, count}` keyed by `merchant_id`.

> **Persistence & Worker Constraint:** There is **no Redis, PostgreSQL, or disk persistence**. Because state is volatile in-memory Python data structures, the server **must** run with `--workers 1`. Any restart, redeploy, or Render Free-tier spin-down clears all stored contexts, conversations, and suppression keys.

---

## 9. Technology Stack

| Component | Technology / Version in Repo | Purpose |
| :--- | :--- | :--- |
| Web Framework | `fastapi` ([`requirements.txt`](requirements.txt)) | REST endpoints, OpenAPI schema, exception handling, static serving |
| ASGI Server | `uvicorn` ([`requirements.txt`](requirements.txt)) | Single-worker ASGI server (`--workers 1`) |
| Schema Validation | `pydantic` v2 ([`schemas.py`](schemas.py)) | Strict request validation and flexible payload schemas (`ConfigDict`) |
| OpenRouter / OpenAI Client | `openai` (`AsyncOpenAI`) | Async chat/responses API client for OpenAI and OpenRouter |
| Gemini Client | `google-genai` | Gemini API client (`gemini-3.1-flash-lite` default) |
| Language / Container | Python `3.11+` (`python:3.11-slim` in [`Dockerfile`](Dockerfile)) | Runtime (`datetime.UTC` requires Python >= 3.11) |
| Frontend UI | Vanilla JS + Tailwind CDN ([`static/index.html`](static/index.html)) | Runtime monitor and WhatsApp simulator |

---

## 10. Project Directory Structure

```text
.
├── .dockerignore               # Excludes .env, .git, venv/.venv, __pycache__, submission.jsonl from Docker context
├── .env.example                # Placeholder environment variables template
├── .gitignore                  # Excludes venv/, .venv/, __pycache__/, *.py[cod], .env*, logs/temp files
├── Dockerfile                  # python:3.11-slim image binding 0.0.0.0:${PORT:-8080} with --workers 1
├── README.md                   # Project documentation
├── bot.py                      # Sync challenge adapter compose(category, merchant, trigger, customer)
├── conversation_guard.py       # Rule-based reactive reply guard (opt-out, auto-reply, off-topic, tech, commit)
├── conversation_handlers.py    # Adapter respond(state, merchant_message) / handle_reply(...)
├── evaluate_expanded.py        # CLI evaluation script against http://localhost:8080 (requires external dataset)
├── generate_submission.py      # Generates 30-record submission.jsonl from external dataset via /v1/tick
├── llm_composer.py             # Golden/deterministic templates + OpenRouter/OpenAI/Gemini fallback composer
├── main.py                     # FastAPI application entry point (main:app) and /v1/* HTTP routes
├── requirements.txt            # Python dependencies (fastapi, uvicorn, pydantic, openai, google-genai)
├── schemas.py                  # Pydantic v2 models for contexts, triggers, tick, and reply contracts
├── state_store.py              # Async in-memory context, suppression, conversation, and auto-reply stores
├── submission.jsonl            # 30 generated canonical JSONL output records
├── validator.py                # ResponseValidator: preamble stripping, 320-char clamping, action normalization
└── static/
    ├── demo_pairs.json         # 30 demo test pairs embedded for the web simulator
    ├── expanded_triggers.json  # 100 expanded test pairs for batch simulation in the web UI
    └── index.html              # WhatsApp simulator & live state monitor UI served at /
```

---

## 11. API Documentation

Base URL (local): `http://localhost:8080`  
Base URL (live): `https://vera-ai-bbob.onrender.com`

| Method | Path | Description | Auth |
| :--- | :--- | :--- | :--- |
| `GET`, `HEAD` | `/` | Serves the WhatsApp Simulator UI ([`static/index.html`](static/index.html)) | None |
| `GET` | `/static/*` | Serves static JSON and UI files | None |
| `GET` | `/v1/healthz` | Returns process health, uptime, and loaded context counts | None |
| `GET` | `/v1/metadata` | Returns team, active `model via provider`, approach, and version metadata | None |
| `POST` | `/v1/context` | Ingests versioned `category`, `merchant`, `customer`, or `trigger` payloads | None |
| `POST` | `/v1/tick` | Evaluates up to 20 `available_triggers` and returns outbound `actions` | None |
| `POST` | `/v1/reply` | Routes an inbound turn through `ConversationGuard` / `LLMComposer` | None |
| `POST` | `/v1/teardown` | Clears all in-memory contexts, conversations, auto-replies, and suppression keys | None |
| `GET` | `/docs`, `/redoc`, `/openapi.json` | Interactive Swagger UI, ReDoc, and OpenAPI 3.1.0 schema | None |

### `GET /v1/healthz`
**Response (`200 OK`):**
```json
{
  "status": "ok",
  "uptime_seconds": 88,
  "contexts_loaded": {
    "category": 0,
    "merchant": 0,
    "customer": 0,
    "trigger": 0
  }
}
```

### `GET /v1/metadata`
**Response (`200 OK`):**
```json
{
  "team_name": "Team AI-agent",
  "team_members": ["Arijit Ajay Kumar"],
  "model": "deepseek/deepseek-chat-v3 via openrouter",
  "approach": "Deterministic context router with isolated state store",
  "contact_email": "team@example.com",
  "version": "1.0.0",
  "submitted_at": "2026-04-26T08:00:00Z"
}
```

### `POST /v1/context`
**Request (`ContextPush`):**
- Required: `scope` (`"category" | "merchant" | "customer" | "trigger"`), `context_id` (`str`), `version` (`int >= 0`), `payload` (`dict`), `delivered_at` (ISO-8601 `datetime`).
- **Important:** For `category` contexts, set `context_id` equal to `payload.slug` (e.g., `"restaurants"`) so `merchant.category_slug` resolves during `/v1/tick` and `/v1/reply`.

```json
{
  "scope": "merchant",
  "context_id": "m_demo_001",
  "version": 1,
  "delivered_at": "2026-12-13T10:00:00Z",
  "payload": {
    "merchant_id": "m_demo_001",
    "category_slug": "restaurants",
    "identity": {
      "name": "Demo Bistro",
      "locality": "Indiranagar",
      "city": "Bengaluru",
      "owner_first_name": "Rohan"
    },
    "performance": {
      "window_days": 30,
      "views": 1200,
      "calls": 45,
      "directions": 80,
      "ctr": 0.042
    }
  }
}
```
**Responses:**
- `200 OK`: `{"accepted": true, "ack_id": "ack_m_demo_001_v1", "stored_at": "2026-12-13T10:00:00.123Z"}`
- `409 Conflict`: `{"accepted": false, "reason": "stale_version", "current_version": 1}`
- `400 Bad Request`: `invalid_scope`, `invalid_payload`, or `validation_error` (note: FastAPI `RequestValidationError` on `/v1/context` is customized to return `400` instead of `422`).

### `POST /v1/tick`
**Request (`TickRequest`):**
- Required: `now` (`datetime`)
- Optional: `available_triggers` (`list[str]`, defaults to `[]`; processes first `20` items)

```json
{
  "now": "2026-12-13T10:05:00Z",
  "available_triggers": ["trg_demo_001"]
}
```
**Responses:**
- `200 OK`:
```json
{
  "actions": [
    {
      "action": "send",
      "body": "...",
      "cta": "natural_question",
      "rationale": "...",
      "conversation_id": "conv_m_demo_001_trg_demo_001_1765620300000",
      "merchant_id": "m_demo_001",
      "customer_id": null,
      "send_as": "vera",
      "trigger_id": "trg_demo_001",
      "suppression_key": "review_theme:m_demo_001:2026-W50"
    }
  ]
}
```
- `400 Bad Request`: `{"error": "validation_error", "details": [...]}`

### `POST /v1/reply`
**Request (`ReplyRequest`):**
- Required: `conversation_id`, `from_role`, `message`, `received_at` (`datetime`), `turn_number` (`int >= 0`)
- Optional: `merchant_id`, `customer_id`

```json
{
  "conversation_id": "conv_demo_001",
  "merchant_id": "m_demo_001",
  "customer_id": null,
  "from_role": "merchant",
  "message": "STOP messaging me",
  "received_at": "2026-12-13T10:06:00Z",
  "turn_number": 1
}
```
**Responses:**
- `200 OK` (Action object: `send`, `wait` with `wait_seconds`, or `end` with `rationale`)
- `400 Bad Request`: `{"error": "validation_error", "details": [...]}`

### `POST /v1/teardown`
Clears all in-memory state (`contexts`, `sent_suppression_keys`, `merchant_auto_replies`, `conversations`).
- **Response (`200 OK`):** `{"status": "success", "message": "State cleared"}`
- **Warning:** Because `/v1/teardown` is unauthenticated and resets global process memory, avoid calling it against a shared production instance unless you intend to wipe all active state.

---

## 12. Installation & Local Setup

**Prerequisites:** Python `3.11+` (`main.py` uses `datetime.UTC`, which was introduced in Python 3.11; Docker uses `python:3.11-slim`).

### Windows (PowerShell)
```powershell
git clone https://github.com/ayushbhardwaj552/Vera-AI.git
cd Vera-AI
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

### Linux / macOS (Bash)
```bash
git clone https://github.com/ayushbhardwaj552/Vera-AI.git
cd Vera-AI
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

---

## 13. Environment Variables

> **Security:** Never commit `.env` or real API keys. Use `.env.example` as a placeholder template locally and configure real keys in Render's Environment settings.

| Variable | Default / Fallback | Required? | Description |
| :--- | :--- | :--- | :--- |
| `LLM_PROVIDER` | `"gemini"` (code) / `"openrouter"` (`.env.example`) | Recommended | Provider selector: `"openrouter"`, `"openai"`, or `"gemini"` |
| `OPENROUTER_API_KEY` | *(none)* | Only for live OpenRouter LLM calls | API key used when `LLM_PROVIDER=openrouter` (falls back to `OPENAI_API_KEY`) |
| `OPENAI_API_KEY` | *(none)* | Only for live OpenAI LLM calls | API key used when `LLM_PROVIDER=openai` (or fallback for `openrouter`) |
| `OPENAI_BASE_URL` | `"https://api.openai.com/v1"` | No | Custom OpenAI-compatible base URL when `LLM_PROVIDER=openai` |
| `GEMINI_API_KEY` | *(none)* | Only for live Gemini LLM calls | API key used when `LLM_PROVIDER=gemini` (falls back to `GOOGLE_API_KEY`) |
| `GOOGLE_API_KEY` | *(none)* | No | Alternate key checked if `GEMINI_API_KEY` is unset |
| `LLM_MODEL` | Provider default | No | Overrides default model (`deepseek/deepseek-chat-v3`, `gpt-4o`, or `gemini-3.1-flash-lite`) |
| `USE_DETERMINISTIC_TEMPLATES` | `""` (false) | No | Set to `true` / `1` / `yes` to enable `_deterministic_action()` templates before LLM calls |
| `TEAM_NAME` | `"Team AI-agent"` | No | Returned by `GET /v1/metadata` |
| `TEAM_MEMBERS` | `"Arijit Ajay Kumar"` | No | Comma-separated list returned by `GET /v1/metadata` |
| `MODEL_NAME` | `"{model} via {provider}"` | No | Overrides `model` string in `GET /v1/metadata` |
| `CONTACT_EMAIL` | `"team@example.com"` | No | Returned by `GET /v1/metadata` |
| `APP_VERSION` | `"1.0.0"` | No | FastAPI version and `/v1/metadata` `version` |
| `SUBMITTED_AT` | `"2026-04-26T08:00:00Z"` | No | Returned by `GET /v1/metadata` |

---

## 14. Running Locally

Start FastAPI via Uvicorn (`main:app`):

```bash
# Single-worker mode matching Docker/production state semantics
uvicorn main:app --host 0.0.0.0 --port 8080 --workers 1

# Or with auto-reload during development
uvicorn main:app --reload --host 0.0.0.0 --port 8080
```

Once running:
- **WhatsApp Simulator UI:** `http://localhost:8080/`
- **Swagger Docs:** `http://localhost:8080/docs`
- **Health Check:** `http://localhost:8080/v1/healthz`

---

## 15. Docker & Render Deployment

### Local Docker
[`Dockerfile`](Dockerfile) uses `python:3.11-slim`, installs [`requirements.txt`](requirements.txt), and binds `0.0.0.0:${PORT:-8080}` with `--workers 1`:

```bash
docker build -t vera-ai .
docker run -d -p 8080:8080 --env-file .env --name vera-ai vera-ai
curl http://localhost:8080/v1/healthz
```

### Render Configuration
Deploy as a **Render Web Service** connected to `ayushbhardwaj552/Vera-AI` (`main` branch):
- **Runtime:** `Docker` (auto-detects [`Dockerfile`](Dockerfile))
- **Health Check Path:** `/v1/healthz`
- **Port Handling:** Render injects `$PORT`; `Dockerfile` executes `uvicorn main:app --host 0.0.0.0 --port ${PORT:-8080} --workers 1`.
- **Environment Variables:** Set `LLM_PROVIDER=openrouter` and `OPENROUTER_API_KEY=<your-key>` (plus optional `TEAM_NAME`, `TEAM_MEMBERS`, `CONTACT_EMAIL`, `SUBMITTED_AT`).

---

## 16. Live Deployment

- **App & Simulator UI:** [https://vera-ai-bbob.onrender.com/](https://vera-ai-bbob.onrender.com/)
- **Health Check:** [https://vera-ai-bbob.onrender.com/v1/healthz](https://vera-ai-bbob.onrender.com/v1/healthz)
- **Metadata:** [https://vera-ai-bbob.onrender.com/v1/metadata](https://vera-ai-bbob.onrender.com/v1/metadata)
- **API Docs (Swagger):** [https://vera-ai-bbob.onrender.com/docs](https://vera-ai-bbob.onrender.com/docs)

---

## 17. Testing Instructions & Coverage

### Current Test Coverage in Repository
- **No automated `pytest` or unit test suite is included** in this repository.
- [`evaluate_expanded.py`](evaluate_expanded.py) and [`generate_submission.py`](generate_submission.py) provide end-to-end HTTP harness scripts targeting `http://localhost:8080`, **but** both scripts point to an external local path (`/Users/arijitajaykumar/Downloads/magicpin-ai-challenge`) that is not shipped inside this repository.
- Standalone [`submission.jsonl`](submission.jsonl) contains 30 pre-generated records, and [`static/demo_pairs.json`](static/demo_pairs.json) / [`static/expanded_triggers.json`](static/expanded_triggers.json) can be exercised interactively through the Simulator UI at `/`.

### Manual API Smoke Test (Local or Deployed)
1. **Health & Metadata:**
   ```bash
   curl https://vera-ai-bbob.onrender.com/v1/healthz
   curl https://vera-ai-bbob.onrender.com/v1/metadata
   ```
2. **Push Category, Merchant, and Trigger (`context_id` matching `slug`):**
   ```bash
   curl -X POST https://vera-ai-bbob.onrender.com/v1/context \
     -H "Content-Type: application/json" \
     -d '{"scope":"category","context_id":"test_cat","version":1,"delivered_at":"2026-12-13T10:00:00Z","payload":{"slug":"test_cat","display_name":"Test"}}'

   curl -X POST https://vera-ai-bbob.onrender.com/v1/context \
     -H "Content-Type: application/json" \
     -d '{"scope":"merchant","context_id":"test_m1","version":1,"delivered_at":"2026-12-13T10:00:00Z","payload":{"merchant_id":"test_m1","category_slug":"test_cat","identity":{"name":"Demo Bistro","locality":"Indiranagar","owner_first_name":"Rohan"},"performance":{"window_days":30,"views":1200,"calls":45,"ctr":0.042}}}'

   curl -X POST https://vera-ai-bbob.onrender.com/v1/context \
     -H "Content-Type: application/json" \
     -d '{"scope":"trigger","context_id":"test_t1","version":1,"delivered_at":"2026-12-13T10:00:00Z","payload":{"id":"test_t1","scope":"merchant","kind":"review_theme_emerged","merchant_id":"test_m1","suppression_key":"test_supp_1","payload":{"theme":"late delivery","occurrences_30d":14,"trend":"up","common_quote":"arrived cold"}}}'
   ```
3. **Evaluate Tick & Reactive Reply:**
   ```bash
   curl -X POST https://vera-ai-bbob.onrender.com/v1/tick \
     -H "Content-Type: application/json" \
     -d '{"now":"2026-12-13T10:05:00Z","available_triggers":["test_t1"]}'

   curl -X POST https://vera-ai-bbob.onrender.com/v1/reply \
     -H "Content-Type: application/json" \
     -d '{"conversation_id":"test_conv_1","merchant_id":"test_m1","from_role":"merchant","message":"STOP messaging me","received_at":"2026-12-13T10:06:00Z","turn_number":1}'
   ```

*(Verified manually against the live Render deployment on 2026-12-13: `GET /`, `/v1/healthz`, `/v1/metadata`, `/docs`, `/openapi.json`, `POST /v1/context`, `POST /v1/tick`, and `POST /v1/reply`—including deterministic templates, OpenRouter DeepSeek-Chat-v3 calls, `409` stale version handling, and `400` validation errors—all returned expected HTTP responses. `POST /v1/teardown` was not invoked on production to avoid wiping shared state.)*

---

## 18. Known Limitations & Future Improvements

### Current Limitations
- **Volatile In-Memory State:** Contexts, conversation histories, auto-reply counters, and suppression keys are stored in Python dictionaries and are lost on Render restarts, redeploys, or Free-tier spin-down; requires `--workers 1`.
- **Unauthenticated Endpoints & Global Teardown:** No authentication protects any endpoint; `POST /v1/teardown` clears all server state globally.
- **Category Lookup Coupling:** `/v1/tick` and `/v1/reply` look up categories by `context_id == merchant.category_slug` rather than indexing by `payload.slug`, and silently skip or return `"LLM timeout fallback."` when unmatched.
- **`window_days` `None` Formatting Bug:** In `llm_composer.py`, `performance.get("window_days", 30)` evaluates to `None` when Pydantic serializes `window_days: null`, injecting `"in Noned"` into LLM fact briefs when `window_days` is omitted.
- **Reactive LLM Prompt Bias & Truncation:** `/v1/reply` passes `trigger={}` and still mandates `already_done_line` (`"I already drafted the next message for approval."`), and `ResponseValidator.clamp_body()` can truncate long deterministic templates mid-phrase at `320` characters.
- **Guard Regex & Per-Merchant Auto-Reply Scope:** `ConversationGuard` uses unanchored word-boundary regexes (e.g., `\bstop\b`, `\bsure\b`) and keys `merchant_auto_replies` by `merchant_id` rather than `conversation_id`.
- **Unused Trigger Expiry & Missing CORS:** `TriggerContext.expires_at` and `TickRequest.now` are not enforced in `/v1/tick`, and `CORSMiddleware` is not configured (`OPTIONS` preflight returns `405`).
- **Standalone Adapter Gaps:** `bot.py:compose()` raises `RuntimeError` inside an active asyncio event loop, and `conversation_handlers.py:handle_reply()` returns the literal `"[LLM COMPOSE STUB]"` for messages that do not match `ConversationGuard` rules.
- **External Dataset Path in Scripts:** `evaluate_expanded.py` and `generate_submission.py` hardcode an author-local `CHALLENGE_ROOT` path not present in the repository.

### Planned / Recommended Improvements
1. **Externalize State & Auth:** Back `state_store.py` with Redis/PostgreSQL for multi-worker horizontal scaling and persistence across Render restarts, and guard `/v1/teardown` behind an admin API key.
2. **Fix Prompt Brief & Clamping Bugs:** Replace `performance.get("window_days", 30)` with `performance.get("window_days") or 30`, tailor `/v1/reply` prompts to `conversation_history`, and clamp bodies at sentence boundaries.
3. **Improve Context Resolution & Guardrails:** Index categories by `slug`, enforce `expires_at`, log LLM errors before falling back, scope auto-reply counters per conversation, and add `CORSMiddleware` if cross-origin browser access is needed.
4. **Add Automated Tests & Portable Datasets:** Add a `pytest` suite (`TestClient` + mocked LLM responses) and make evaluation scripts load from in-repo `static/` files by default.
