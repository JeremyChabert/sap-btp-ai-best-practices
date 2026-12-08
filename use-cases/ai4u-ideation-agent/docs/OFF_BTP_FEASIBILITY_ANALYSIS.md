# AI4U Ideation Agent: Component Analysis and Feasibility of Running It Outside SAP BTP

**Scope:** a plumbing analysis of the source code in `use-cases/ai4u-ideation-agent`. It covers which components exist, how they connect, and what depends on SAP BTP. No code is proposed or changed.

**Method:** a read of the source code itself (`api/`, `ui/`, `manifest.yaml`, `xs-security.json`, `deploy.sh`), checked against the existing docs (`README.md`, `docs/ARCHITECTURE.md`, `docs/CONFIGURATION.md`). Where the docs and the code disagree, this document follows the code.

---

## 1. Executive summary

| Question | Answer |
|---|---|
| **Is it feasible?** | **Yes.** The application core (FastAPI + LangGraph + Vanilla JS/UI5 Web Components) is standard open-source software. It does not use SAP CAP, the SAP Cloud SDK, HDI, the approuter or any other BTP runtime framework. |
| **Is it legally possible?** | **Yes, with conditions.** The code is under Apache 2.0, so copying, modifying and redistributing it is allowed if the license and NOTICE terms are kept. SAP trademarks (logo, product names) must not be reused for a derived service. The SAP Discovery Center catalog data in `data/AI Features Data.csv` needs separate checking (see §6). |
| **Where are the dependencies?** | In **5 integration points**: LLM access (SAP AI Core / Gen AI Hub SDK), persistence (SAP HANA Cloud through `hdbcli`), authentication (XSUAA, plus optional SAP CDC), file storage (BTP Object Store, which is S3), and the runtime (Cloud Foundry `VCAP_SERVICES`, buildpacks). |
| **Hardest part** | **LLM access.** The `gen_ai_hub` SDK is imported in 4 modules and used in 3 different styles: the LangChain proxy, Orchestration v2, and the native OpenAI Responses API. About 8 modules reach it through the `make_llm()` factory. Perplexity "Sonar" is reached only through AI Core Orchestration. |
| **Easiest parts** | Object Store (already generic S3 through `aioboto3`), the runtime (one Uvicorn process and one Vite process), and the UI (UI5 Web Components are an open-source npm package). |
| **What does not port by just changing the plumbing** | The *domain content*. The prompts, the 16 skills and the AI feature catalog are written to recommend **SAP BTP** solutions and to produce intents for **Joule Studio**. Moving off BTP keeps that behavior unless the content is rewritten too (see §5.3). |
| **Rough effort** | Rehost with SAP services still consumed remotely: **S** (days). Full decoupling from SAP: **M** (2–4 weeks for one developer who knows the stack). Full decoupling plus re-targeting the content to a non-SAP domain: **L** (add the prompt-engineering and evaluation work). |

---

## 2. High-level component diagram

### 2.1 Logical components (as deployed today on SAP BTP)

```mermaid
flowchart LR
    %% ---------- Actors ----------
    user([End user<br/>browser])
    extAgent([External agent<br/>e.g. Joule / A2A client])

    %% ---------- BTP Cloud Foundry ----------
    subgraph CF["SAP BTP — Cloud Foundry space"]
        direction TB

        subgraph UIAPP["App: ai4u-ideation-agent-ui (Node.js buildpack)"]
            ui["Web front end<br/>Vanilla JS + UI5 Web Components<br/>(served by Vite)"]
        end

        subgraph APIAPP["App: ai4u-ideation-agent-api (Python buildpack)"]
            direction TB
            gw["HTTP API layer (FastAPI)<br/>CORS · auth guard · token proxy<br/>REST routers: conversations, upload,<br/>canvas (SSE), sharing, events,<br/>submissions, handover, admin, telemetry"]
            a2a["A2A JSON-RPC endpoint<br/>+ agent card"]

            subgraph AGENTS["Agent layer (LangGraph)"]
                ideation["Ideation agent<br/>(interview graph + response contract)"]
                provoc["Provocateur / Reimagine<br/>(question steering, reframing)"]
                handover["Handover agent<br/>(form-filling tool loop)"]
                evalsvc["Evaluator / scoring"]
                skills[("Skill catalog<br/>16 SKILL.md files<br/>+ AI feature CSV")]
            end

            subgraph BG["Background enrichment (in-process asyncio tasks)"]
                bgcse["Company profiling (CSE)"]
                bgppx["Market research (Perplexity)"]
                bgli["Hiring signals (LinkedIn)"]
                bgcat["Catalog matching"]
                bgref["Reframe"]
            end

            files["File processing<br/>(text extraction, multimodal analysis,<br/>PDF/JSON export)"]
            dal["Data access layer<br/>(hdbcli, one shared _execute helper)"]
            obs["LLM usage logging<br/>(structured JSON on stdout)"]
            ver["Version check / telemetry ping"]
        end

        xsuaa["XSUAA<br/>(OAuth2 / JWT issuer)"]
        logs["Loggregator →<br/>SAP Cloud Logging"]
    end

    %% ---------- BTP managed services ----------
    subgraph BTPSVC["SAP BTP managed services"]
        aicore["SAP AI Core — Generative AI Hub<br/>(LLM proxy + Orchestration v2)<br/>GPT-5.4 · Gemini 2.5 Flash · Sonar Pro"]
        hana[("SAP HANA Cloud<br/>16 tables: conversations, messages,<br/>research, canvas, shares, events,<br/>submissions, handover, telemetry")]
        os3[("BTP Object Store<br/>(S3-compatible)")]
    end

    %% ---------- Other external ----------
    subgraph EXT["Other external systems (optional)"]
        cdc["SAP Customer Data Cloud<br/>(Gigya) — OTP login"]
        cse["SAP Company Search Engine<br/>(SAP-internal)"]
        li["LinkedIn public<br/>jobs-guest endpoints"]
        upstream["SAP-hosted version /<br/>telemetry endpoint"]
    end

    %% ---------- Flows ----------
    user -->|HTTPS| ui
    ui -->|PKCE authorize| xsuaa
    ui -->|OTP login, optional| cdc
    ui -->|REST + Bearer JWT| gw
    extAgent -->|JSON-RPC| a2a

    gw -->|token exchange proxy<br/>+ JWKS validation| xsuaa
    gw -->|JWT validation, optional| cdc
    gw --> ideation
    gw --> handover
    gw --> evalsvc
    gw --> files
    a2a --> ideation

    ideation --> provoc
    ideation --> skills
    ideation -->|starts| BG

    ideation -->|LLM calls| aicore
    provoc --> aicore
    handover --> aicore
    evalsvc --> aicore
    files --> aicore
    bgppx --> aicore
    bgcat --> aicore
    bgref --> aicore

    bgcse --> cse
    bgli --> li

    ideation --> dal
    BG --> dal
    gw --> dal
    dal --> hana
    files --> os3

    obs --> logs
    ver --> upstream
```

### 2.2 The same diagram reduced to "seams"

Each seam is a point where a SAP-specific service could be swapped for something else.

```mermaid
flowchart TB
    subgraph CORE["Portable core (no SAP dependency)"]
        UI["Front end<br/>JS + UI5 Web Components (OSS)"]
        API["FastAPI routers + business logic"]
        LG["LangGraph agents, prompts, skills"]
    end

    S1{{"Seam 1 — LLM access<br/>ideation_agent/common.py :: make_llm()<br/>+ 3 direct gen_ai_hub call sites"}}
    S2{{"Seam 2 — Persistence<br/>ideation_agent/hana_store.py :: _execute/_fetch_*<br/>+ hana_users.py"}}
    S3{{"Seam 3 — Identity<br/>api/app/auth.py, api/app/main.py (token proxy)<br/>ui/src/services/auth.js, cdc.js"}}
    S4{{"Seam 4 — Blob storage<br/>api/app/services/object_store.py"}}
    S5{{"Seam 5 — Runtime & config<br/>manifest.yaml, VCAP_SERVICES parsing,<br/>deploy.sh / setup.sh (cf CLI)"}}
    S6{{"Seam 6 — Optional externals<br/>CSE, CDC, LinkedIn, version/telemetry"}}

    API --> S1 & S2 & S3 & S4 & S6
    LG --> S1
    UI --> S3
    CORE --- S5
```

---

## 3. Component inventory

| # | Component | Location | Technology | SAP-specific? |
|---|---|---|---|---|
| 1 | Web front end | `ui/` | Vanilla JS, `@ui5/webcomponents` 2.x, Vite 7, `marked`, `panzoom` | **No.** UI5 Web Components are Apache-2.0 on npm. Only branding (SAP logos) and the XSUAA/CDC login calls are SAP-specific. |
| 2 | HTTP API | `api/app/main.py`, `api/app/routers/*` (11 routers) | FastAPI, Uvicorn | **No**, apart from the `/api/auth/token` proxy to XSUAA. |
| 3 | Ideation agent | `api/ideation_agent/agent.py`, `state.py`, `system_prompt.py`, `response_contract.py` | LangGraph `StateGraph`, LangChain core | Framework: **no**. LLM client: **yes** (through `make_llm`). Content: **yes**, because the prompts target SAP BTP and Joule Studio. |
| 4 | Provocateur / Reimagine | `api/ideation_agent/provocateur.py` | LangChain + `make_llm` | Through `make_llm` only. |
| 5 | Handover agent + prefill | `handover_agent.py`, `handover_prefill.py` | LangGraph tool loop | Through `make_llm` only. |
| 6 | Evaluator | `api/app/services/evaluation.py` | **Gen AI Hub Orchestration v2** (Gemini 2.5 Flash) | **Yes**, a direct SDK call. |
| 7 | File processing | `api/app/routers/ideation_agent.py` (`_analyze_document_via_responses_api`), `file_processor.py`, `text_extraction.py`, `handover_export.py` | `gen_ai_hub` native OpenAI client (Responses API, `input_file`), `pypdf`, `python-docx`, `fpdf2`, Pillow | **Yes** for the multimodal analysis; the rest is generic. |
| 8 | Background enrichment | `*_background.py`, `tools/perplexity_research.py`, `tools/company_search.py`, `tools/linkedin_research.py` | `asyncio.create_task`, `httpx`, `requests` | Perplexity: **yes** (AI Core Orchestration). CSE: **yes** (SAP-internal service). LinkedIn: no SAP dependency, but it scrapes LinkedIn's public guest endpoints. |
| 9 | Skill catalog / MCP | `skill_catalog.py`, `skills/*/SKILL.md`, `tools/mcp_server.py`, `data/AI Features Data.csv` | Files on disk, FastMCP over stdio | Mechanism: **no**. Content: **yes** (SAP BTP AI capabilities and Discovery Center data). |
| 10 | Data access layer | `ideation_agent/hana_store.py` (shared `_execute`, `_fetch_one`, `_fetch_all`), `app/services/hana_*.py` (8 stores) | `hdbcli` DB-API, `asyncio.to_thread` | **Yes**, but the SQL is mostly ANSI (see §4.2). |
| 11 | Object storage | `app/services/object_store.py` | `aioboto3` (S3 API) | **Hardly.** Only the `VCAP_SERVICES["objectstore"]` lookup is SAP-specific. |
| 12 | Authentication | `app/auth.py`, `app/services/cdc.py`, `ui/src/services/auth.js`, `cdc.js` | PyJWT + JWKS, OAuth2 PKCE | **Yes** (XSUAA endpoints, claim names, CDC/Gigya). |
| 13 | Observability | `app/observability/llm_usage_logging.py` | JSON on stdout | Barely: it reads `VCAP_APPLICATION` for metadata and labels the provider `sap-ai-core`. |
| 14 | Version check / telemetry | `app/services/version_check.py`, `hana_telemetry.py`, `routers/telemetry.py` | `httpx` | **Yes.** It pings an SAP-hosted endpoint with an installation ID and usage counts (see §4.6). |
| 15 | Deployment | `manifest.yaml`, `xs-security.json`, `deploy.sh`, `setup.sh` | cf CLI, buildpacks | **Yes**, all of it. |

---

## 4. Coupling analysis per seam

### 4.1 Seam 1: LLM access (SAP AI Core / Generative AI Hub). Effort: **Medium**. Criticality: **High**.

**What the code does today**

| Access style | Where | Models |
|---|---|---|
| LangChain proxy classes `gen_ai_hub.proxy.langchain.{openai,google_genai,amazon}` behind one factory, `make_llm(provider, model_name, …)` | `ideation_agent/common.py`, called from `agent.py`, `provocateur.py`, `handover_agent.py`, `handover_prefill.py`, `catalog_matching_background.py`, `reframe_background.py`, `app/routers/ideation_agent.py` (title generation) | `gpt-5.4` (hard-coded constant `AGENT_LLM_MODEL` in `agent.py`), `gemini-2.5-flash` |
| Orchestration v2 service (`gen_ai_hub.orchestration_v2`) | `tools/perplexity_research.py`, `app/services/evaluation.py` | `sonar-pro` (Perplexity), Gemini 2.5 Flash |
| Native OpenAI Responses API through the proxy (`get_proxy_client("gen-ai-hub")`, `set_deployment`) | `app/routers/ideation_agent.py` → `_analyze_document_via_responses_api` | `gpt-5.4`, with `input_file` and `reasoning.effort` |
| Conversation title generation (through `make_llm`) | `app/routers/ideation_agent.py` | `IDEATION_TITLE_MODEL` (default `gpt-4o-mini`) |

AI Core provides three things here: **(a)** one credential and endpoint for several model vendors, **(b)** deployment discovery (model name → deployment ID), and **(c)** Perplexity Sonar served as a "model" through the orchestration API.

**Why this is the main seam**
- The factory pattern (`make_llm`) already isolates about 80% of the calls. Its signature takes `provider` and `model_name`, so the change is mostly to what the factory instantiates.
- The remaining 20% are three direct call sites with SDK-specific request and response shapes (orchestration templates, the `orchestration_result` usage field, the proxy deployment context manager). Each needs its own replacement.
- Some code works around quirks of the Gen AI Hub proxy (for example `json_mode=False  # bind() breaks gen_ai_hub proxy` in `provocateur.py`). After a migration these become simplifications, but they need retesting.
- Prompts and parameter choices are tuned and evaluated against specific models (GPT-5.4 reasoning, Gemini Flash for catalog matching, Sonar Pro for web research). Changing model vendors means re-running the evaluation harness in `ideation_agent/tests/eval/` and `test_provocateur_4way`.

**Replacement options outside BTP**

| Option | How it fits | Trade-off |
|---|---|---|
| **Direct vendor APIs** (OpenAI, Google Gemini, Perplexity) through the standard LangChain integrations | Closest one-to-one mapping. The same model families are available, Perplexity has its own API, and the OpenAI Responses API is native. | Several API keys and contracts; no central governance. |
| **Azure OpenAI / Google Vertex AI / AWS Bedrock** | Enterprise hosting, data residency and private networking. | Perplexity is not offered on all of them, so the web-research feature needs a separate provider. The Responses API `input_file` support varies by platform. |
| **An LLM gateway** (LiteLLM, Portkey, Kong AI Gateway or similar) | Recreates what AI Core provides: one endpoint, many vendors, routing, cost tracking. Takes the least code change because everything becomes OpenAI-compatible. | One more component to run. |
| **Self-hosted open models** (vLLM / Ollama + Llama, Mistral, Qwen…) | Full sovereignty. | Quality regressions are likely on the reasoning-heavy Provocateur/Reimagine steps and on the multimodal file analysis. No web-grounded research without another search API. |
| **Keep SAP AI Core and call it from outside BTP** | AI Core is reachable over the internet with OAuth client credentials (`AICORE_*` env vars, already supported for local development). | Not "outside SAP". It still needs a BTP subaccount and an AI Core entitlement. A valid *hybrid* step (see §5.1). |

### 4.2 Seam 2: Persistence (SAP HANA Cloud). Effort: **Low–Medium**. Criticality: **High**.

**What the code does today**
- 16 tables, created automatically on first use (`CREATE TABLE` / `CREATE COLUMN TABLE` in `hana_store.py` and `app/services/hana_*.py`).
- All access goes through `hdbcli.dbapi` wrapped in `asyncio.to_thread`, almost entirely through **one shared helper** (`_execute`, `_fetch_one`, `_fetch_all` in `ideation_agent/hana_store.py`). `hana_users.py` opens its own connection.
- JSON blobs are stored in `NCLOB` columns (`AGENT_STATE_JSON`, `PAYLOAD_JSON`, `METADATA_JSON`, …). The agent's state is serialized JSON, not a LangGraph checkpointer, so no HANA-specific LangGraph saver is involved.
- **No** HANA-only features are used: no vector engine, no calculation views, no HDI containers, no full-text search, no graph. (Vector SQL appears only as *example text* inside the `vector-rag-*` SKILL.md files that the LLM reads.)

**HANA-specific SQL to translate**

| HANA construct | Portable equivalent (for example PostgreSQL) |
|---|---|
| `CREATE COLUMN TABLE` | `CREATE TABLE` |
| `NCLOB`, `NVARCHAR(n)` | `TEXT` / `JSONB`, `VARCHAR(n)` |
| `UPSERT … WITH PRIMARY KEY` (canvas tiles and a few other places) | `INSERT … ON CONFLICT (pk) DO UPDATE` |
| LOB objects returned with `.read()` (`hana_handover.py`) | Plain strings |
| `?` parameter markers (hdbcli `qmark`) | `%s` (psycopg) — or use a driver/ORM that accepts `qmark` |
| "Table already exists" handled by catching the HANA error | `CREATE TABLE IF NOT EXISTS` |

`LIMIT … OFFSET`, `CURRENT_TIMESTAMP` and `DESC` indexes already work on PostgreSQL. This is a **mechanical translation**. The risk is correctness (roughly 180 SQL statements across about 11 files, including raw SQL in `app/routers/admin.py` and `app/routers/canvas.py`, not only in the store modules), not architecture.

**Replacement options:** PostgreSQL (the natural choice; `JSONB` also improves the JSON blobs), MySQL/MariaDB, or SQLite for a single-node or demo deployment. A cloud-managed PostgreSQL (RDS, Cloud SQL, Azure Database, Neon…) keeps the "managed service" property HANA Cloud gives today.

### 4.3 Seam 3: Identity and authentication (XSUAA, optional SAP CDC). Effort: **Low–Medium**. Criticality: **High** (security).

**What the code does today**
- **Front end** (`ui/src/services/auth.js`): OAuth 2.0 Authorization Code + **PKCE** against `${VITE_XSUAA_URL}/oauth/authorize`, with a SAP-specific `login_hint` for the identity-provider origin (`VITE_XSUAA_IDP_ORIGIN`, default `sap.default`). Tokens are kept in browser storage.
- **Back end token proxy** (`POST /api/auth/token` in `main.py`): adds the `client_secret` on the server side and forwards to `{xsuaa_url}/oauth/token` (code and refresh grants).
- **Back end validation** (`auth.py`): fetches the JWKS from `{xsuaa_url}/token_keys`, checks RS256, audience = client ID and expiry (issuer checking is **disabled**), then maps the XSUAA claims `user_name`, `email`, `given_name`, `family_name`, `user_id` to an internal `UserIdentity`.
- **Optional CDC** (`services/cdc.py`, `ui/src/services/cdc.js`): email OTP through Gigya, Gigya JWT validation, and server-side writes to CDC accounts (login data, `data.role` for admin). Tokens are recognized by an `apiKey` claim.
- **Authorization model**: no XSUAA scopes or role collections are used (`xs-security.json` declares only redirect URIs). Admin rights come from the `ADMIN_EMAILS` allowlist (or the CDC role). **Every authorization decision is made in the application**, which makes migration much easier.

**Assessment:** XSUAA is used here as a **generic OIDC/OAuth2 provider**. The flows (PKCE, JWKS, RS256) are standard. Only these are SAP-specific: endpoint paths (`/oauth/authorize`, `/oauth/token`, `/token_keys`), claim names, the IdP-origin hint, and reading the config from `VCAP_SERVICES`.

**Replacement options:** any OIDC provider, such as Keycloak, Microsoft Entra ID, Auth0/Okta, Google Identity or AWS Cognito. Map the endpoints through OIDC discovery (`/.well-known/openid-configuration`) and map the claims (`sub`/`preferred_username`/`email`). The CDC "external users by email OTP" path maps to passwordless email login, which Auth0, Cognito, Keycloak (with an extension) and Entra External ID all offer. Switching to an OIDC provider that supports public clients with PKCE could remove the token proxy altogether. Keeping it is simpler and is still valid.

**Watch out for:** identity continuity. `USER_ID` values stored in HANA come from XSUAA/CDC subjects. When moving existing data, user IDs must be re-keyed (by email, for example), or users lose their conversations, shares, events and canvases.

### 4.4 Seam 4: Blob storage (BTP Object Store). Effort: **Very low**.

`object_store.py` already uses the generic S3 API (`aioboto3`) with an optional custom endpoint (`OBJECT_STORE_HOST`). Only the credential lookup in `VCAP_SERVICES["objectstore"]` is BTP-specific, and env-var fallbacks already exist. It works unchanged with AWS S3, MinIO, Cloudflare R2, Ceph, Scaleway, OVH and others. Azure Blob or GCS would need either their S3-compatible gateways or a small adapter.

### 4.5 Seam 5: Runtime, configuration and deployment (Cloud Foundry). Effort: **Low**.

- **Runtime shape:** 2 processes, `uvicorn app.main:app` (Python 3.11+) and `vite --host` (Node 22). Both are trivially containerized and run on Docker Compose, Kubernetes, Azure Container Apps, Cloud Run, ECS, Fly.io, a plain VM and so on.
- **`VCAP_SERVICES` coupling:** read in 5 places (XSUAA, the token proxy secret, Object Store, HANA fallback, observability metadata). In each one, **env vars take precedence or exist as a fallback**, so the code already runs without CF (that is how local development works).
- **Deployment tooling:** `manifest.yaml`, `deploy.sh` and `setup.sh` rely on the cf CLI and would be replaced by Dockerfiles, Compose/Helm manifests and a CI pipeline.
- **Points found in the code that matter on a new platform:**
  1. **The UI is served by the Vite *dev server* in production** (`"start": "vite --host 0.0.0.0"`, 4 GB memory in `manifest.yaml`). Outside CF, the clean equivalent is `vite build` plus static hosting (Nginx, a CDN, object-storage website). This is an improvement, not a blocker. Note that the `VITE_*` variables are then fixed at build time.
  2. **In-process state means one instance.** Background enrichment tasks (`_TASKS`/`_RESULTS` dicts in each `*_background.py`), in-flight request tracking and per-conversation locks (`_TASKS`, `_INFLIGHT`, `_CTX_LOCKS` in `routers/ideation_agent.py`), canvas change notification for SSE (`_canvas_changed` in `hana_canvas.py`) and the file cache all live **in Python memory**. Results are written to HANA as well, but coordination is not. The API should therefore run as **one replica** (or with sticky sessions) unless this state moves to a shared store such as Redis. The same limit applies on CF today. Container platforms just make horizontal scaling easier to turn on by accident.
  3. **The MCP tool server is spawned as a stdio subprocess** (`tools/__init__.py`, `MCP_ENABLED` defaults to true). This works in any container, but the image must allow subprocesses, and `MCP_SERVERS_JSON` can point to remote MCP servers instead.
- **Logging:** structured JSON on stdout is picked up by any container log pipeline (Loki, ELK, CloudWatch, Datadog…). Nothing needs to change.

### 4.6 Seam 6: Optional external dependencies

| Dependency | Status outside BTP | Recommendation |
|---|---|---|
| **SAP Company Search Engine (CSE)** | SAP-internal and unreachable for third parties. Already disabled unless `CSE_URL`/`CSE_KEY` are set. | Leave it off, or replace it with a commercial company-data API (Crunchbase, Clearbit/HubSpot, OpenCorporates, Dun & Bradstreet…) behind the same background-task interface. |
| **SAP Customer Data Cloud (CDC/Gigya)** | Usable outside BTP (it is a SaaS), but it is an SAP commercial product. | Replace it with the chosen OIDC provider's passwordless feature (§4.3). |
| **Perplexity Sonar** | Today it is reachable only through AI Core Orchestration. | Use the Perplexity API directly, or another web-grounded search (Tavily, Exa, Brave Search API + an LLM). |
| **LinkedIn job scraping** | Technically independent of SAP. | **Legal and terms-of-service risk.** It scrapes LinkedIn's unauthenticated "jobs-guest" endpoints. A derived commercial service should get legal advice or drop the feature. |
| **Version check / telemetry ping** | **Enabled by default.** It calls an SAP-hosted CF endpoint (`…cfapps.eu10-005.hana.ondemand.com/api/telemetry/version`) with an installation ID, the version, and aggregate usage counts (conversations, users, submissions). Note: `.env.example` and the docs mention a GitHub raw URL, but the default in the code is the SAP-hosted endpoint. | Set `UPDATE_CHECK_ENABLED=false` or point `UPDATE_CHECK_URL` at your own endpoint. Running outside BTP does not stop data being sent to SAP — this setting does. |

---

## 5. Feasibility: IF and HOW

### 5.1 IF: verdict

**It is feasible, and the architecture is favorable.** Four structural facts support this:

1. **No BTP programming model.** The app does not use CAP, CDS, the SAP Cloud SDK, the approuter, HDI, Destination/Connectivity services or the BTP Kyma/CF SDKs. It is a "12-factor-ish" Python + JS application that happens to be deployed on CF.
2. **Integration through standard protocols.** OAuth2/OIDC + JWKS for identity, the S3 API for files, DB-API SQL for data, HTTP/JSON for everything else.
3. **Existing abstractions.** `make_llm()`, the `hana_store._execute` helper, `get_object_store()` and `get_current_user()` are natural replacement points. Feature flags already let you turn off CSE, CDC, Perplexity, LinkedIn and the update check.
4. **Env-var-first configuration.** Every BTP binding has an env-var fallback, because local development already runs outside CF.

**Real constraints, to be acknowledged:**
- **Model parity is not guaranteed.** Prompts, the response contract and the Provocateur/Reimagine pipeline were tuned against GPT-5.4, Gemini 2.5 Flash and Sonar Pro. A different provider, even serving the same model families, needs an evaluation pass with the existing test and eval harness. Self-hosted open models may lower quality noticeably.
- **The service would still "think SAP".** See §5.3.
- **Identity migration of existing data** if production data is moved (§4.3).
- **Single-instance design** (§4.5) has to be kept in mind on any new platform.

### 5.2 HOW: three levels of appropriation

```mermaid
flowchart LR
    L0["Today<br/>Everything on SAP BTP"]
    L1["Level 1 — Rehost (hybrid)<br/>Runtime off BTP;<br/>AI Core, HANA Cloud, XSUAA<br/>consumed remotely"]
    L2["Level 2 — Decouple<br/>No SAP service at runtime;<br/>same functional service"]
    L3["Level 3 — Re-target<br/>Content and prompts no longer<br/>SAP-BTP / Joule specific"]
    L0 --> L1 --> L2 --> L3
```

#### Level 1: Rehost (hybrid). Effort **S**.
- Move the two processes into containers on any platform. Supply the existing `AICORE_*`, `HANA_*`, `XSUAA_*` and `OBJECT_STORE_*` env vars explicitly instead of through `VCAP_SERVICES`.
- Add the new UI origin to `ALLOWED_ORIGIN` (CORS) and to the XSUAA redirect URIs (`xs-security.json`).
- **No source change is needed** in principle, because the env-var fallbacks already exist.
- *Value:* platform freedom and cost control on compute. *Limit:* still needs a BTP subaccount, AI Core and HANA Cloud entitlements, and still sends data to SAP-hosted services.

#### Level 2: Full decoupling. Effort **M**.
Order the work by risk, and keep the same API contract so the front end barely changes.

| Step | Seam | What changes (plumbing only) | Verification |
|---|---|---|---|
| 1 | Runtime | Containers + static UI build; IaC replaces `manifest.yaml`/`deploy.sh`; a single API replica | Smoke test of `/health` and the UI |
| 2 | Blob | Point the S3 env vars at the new store (MinIO, S3…) | `app/tests/test_object_store.py`, `test_upload_endpoint.py` |
| 3 | Persistence | Replace the DB driver behind the shared helper (and the separate connection in `hana_users.py`); translate DDL and the raw SQL in the store modules and the admin/canvas routers, including the HANA-only SQL listed in §4.2; migrate data if needed | `api/tests/test_hana_*.py`, end-to-end conversation, rewind, sharing, canvas |
| 4 | Identity | Swap XSUAA for an OIDC provider (discovery, JWKS, claim mapping, PKCE in the UI); replace or drop CDC; re-key user IDs if data is migrated; **turn issuer validation on** | `app/tests/test_track_login.py`, manual login and logout, refresh |
| 5 | LLM | Point `make_llm()` at the new provider or gateway; replace the 3 direct call sites (Perplexity research, evaluator, document analysis); make the model names configurable (`AGENT_LLM_MODEL` is hard-coded) | Unit tests, then `tests/eval/` and `test_provocateur_4way` to compare quality with the BTP baseline |
| 6 | Externals | Disable or replace CSE; review LinkedIn legally; **disable or redirect the version and telemetry ping** | Config review |

The recommended order is runtime → blob → DB → identity → LLM. Each step can be tested alone. A practical trick is to keep AI Core (the hybrid setup) until every other seam is stable, then swap the LLM layer last, because it is the step whose result affects *answer quality* rather than just whether things work.

#### Level 3: Re-targeting the service. Effort **L**.
This is not plumbing, but the decision depends on it, so it is noted here. The intelligence of the service is SAP-specific:
- `system_prompt.py` presents the agent as *"a conversational SAP BTP AI ideation agent"* whose output *"feeds directly into Joule Studio"* and mentions SAP LeanIX, the SAP Knowledge Graph and the Business Accelerator Hub.
- The 16 `skills/*/SKILL.md` files describe SAP BTP AI capabilities (Gen AI Hub, HANA Vector, AI Core Document Grounding, narrow-AI services on BTP…).
- `data/AI Features Data.csv` is an export of the **SAP Discovery Center AI-feature catalog**, used by catalog matching.
- The evaluator scores proposals for Joule Studio readiness. The handover export targets SAP delivery handover.

If the goal is "the same service" (an ideation tool for SAP BTP AI use cases that happens to run elsewhere), this content stays as it is. If the goal is a **vendor-neutral** ideation service, or one aimed at another stack such as Azure AI, AWS or an internal platform, then the prompts, skills, catalog, evaluation rubric and export template must be rewritten, and the evaluation suite re-baselined. That is where most of the effort goes, not in the plumbing.

### 5.3 Equivalence map (summary)

| Function | On SAP BTP today | Outside BTP — typical choices |
|---|---|---|
| Compute | CF Python + Node.js buildpacks | Containers on Kubernetes / Container Apps / Cloud Run / ECS / VM |
| UI hosting | Vite dev server on CF | Static build on Nginx / CDN / bucket website |
| LLM access | SAP AI Core Gen AI Hub (proxy + Orchestration v2) | Vendor APIs, Azure OpenAI / Vertex / Bedrock, or an LLM gateway (LiteLLM, Portkey…) |
| Web-grounded research | Perplexity Sonar through AI Core | Perplexity API, Tavily, Exa, Brave Search + LLM |
| Relational persistence | SAP HANA Cloud (`hdbcli`) | PostgreSQL (managed), MySQL, SQLite for single-node use |
| File storage | BTP Object Store (S3) | AWS S3, MinIO, R2, GCS/Azure Blob through S3 gateways |
| Workforce identity | XSUAA (+ IdP federation) | Keycloak, Entra ID, Okta/Auth0, Cognito, Google Identity |
| External-user OTP | SAP CDC (Gigya) | Passwordless email from the chosen IdP |
| Company profiling | SAP CSE (internal) | Commercial company-data APIs, or disabled |
| Logs | Loggregator → SAP Cloud Logging | Any stdout log collector |
| Secrets & bindings | `VCAP_SERVICES`, `cf set-env` | Env vars from a secret manager (Vault, AWS/Azure/GCP secret stores, Kubernetes Secrets) |
| Background coordination | In-process asyncio (single instance) | The same, or Redis/a queue to scale out |

---

## 6. Risks and points of attention

| Risk | Severity | Note |
|---|---|---|
| Quality drift after changing LLM provider or model | **High** | Use the existing eval harness as an acceptance gate; compare against a BTP baseline run. |
| Unwanted data flow to SAP (version-check telemetry on by default) | **Medium** | Disable it explicitly in the new deployment. |
| Licensing and IP | **Medium** | Apache 2.0 allows appropriation, provided the LICENSE is kept and changes are stated. SAP **trademarks and logos** (`ui/public/images/SAP_logo*`, login page, `index.html`) must be removed. The **Discovery Center catalog CSV** and SAP product descriptions in the skills are SAP content, so check the terms that apply to them before reusing them in a commercial derived service. |
| LinkedIn scraping (terms of service) | **Medium** | Keep it disabled unless legal review approves it. |
| Identity re-keying when migrating existing data | **Medium** | Plan an email-based mapping, or start with empty data. |
| Horizontal scaling breaks background tasks, locks and SSE | **Medium** | Run one replica, or externalize state first. |
| Weak JWT validation carried over (`verify_iss: False`) | **Low–Medium** | Turn issuer validation on with the new IdP. |
| Dev server serving the UI in production | **Low** | Fix it during the move (static build). |
| Losing enterprise properties that BTP provides by default (SSO federation, managed backups, data residency, SAP support) | Context-dependent | Must be rebuilt with the chosen platform's equivalents. |

---

## 7. Conclusion

The AI4U Ideation Agent is an **open-source Python/JavaScript application hosted on SAP BTP**, not an application built on top of BTP-specific frameworks. Its links to SAP are concentrated in a few well-isolated integration points, and most of them already use open protocols (OIDC/JWT, S3, SQL, HTTP). Running **the same service outside SAP BTP is feasible**:

- **quickly** in a hybrid setup (compute moved, SAP AI services still consumed remotely);
- **with moderate, mechanical effort** for full decoupling, where LLM access is the one seam that needs care, mainly for quality validation rather than wiring;
- **with significant, non-technical effort** only if the service should also stop being an *SAP BTP* ideation assistant, because its prompts, skills and catalog encode SAP-specific knowledge.
