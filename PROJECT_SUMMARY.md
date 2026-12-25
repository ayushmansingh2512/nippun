# A24 Multi-Agent Healthcare Platform (`nippun`) — Comprehensive Technical & Architectural Summary

> **Repository**: `https://github.com/ayushmansingh2512/nippun` (remote `origin` of local workspace `a24-healthcare`)  
> **Live Frontend Deployment**: `https://nippun-xdbi.vercel.app/` (`A24 // Autonomous Multi-Agent Healthcare Platform`)  
> **Author**: Ayushman Singh  

---

## 1. Executive Overview & Project Mapping

The **A24 Multi-Agent Healthcare Platform** is a full-stack, autonomous clinical telemetry, multi-agent diagnostics, and Google Workspace actuation web application designed around an **A24 editorial film aesthetic**.

All three references point to the **same unified codebase**:
1. **Local Workspace (`a24-healthcare/`)**: Contains the complete monorepo (`frontend/`, `backend/`, `cloudflare-proxy/`, and deployment/spec files).
2. **GitHub Repository (`ayushmansingh2512/nippun`)**: The `origin` remote repository hosting the TypeScript/React frontend, Python/FastAPI backend, and Cloudflare Worker Gemini proxy.
3. **Live Vercel Deployment (`https://nippun-xdbi.vercel.app/`)**: Serves the production Vite-built React SPA from `frontend/` with SPA rewrites configured in `frontend/vercel.json`.

### What the Platform Does
1. **Ingests & Parses Medical Lab Reports**: Users upload PDF or image lab reports. The platform extracts text (`PyPDF2`) and sends both raw text and multimodal file bytes to Gemini Vision, backed by a heuristic regex biomarker scanner (`COMMON_LAB_PATTERNS`) to structure biomarkers, flag abnormal values (`NORMAL`, `LOW`, `HIGH`, `CRITICAL`), and derive clinical conditions.
2. **Provides 4 Specialized AI Agents on an Interactive Stage**: Users interact with four animated 2D plush canvas avatars (`bot-avatars`) on a diagonal stage. Clicking an avatar opens a slide-over workspace drawer with both a **Console** (structured tools, biomarker tables, doctor cards, report upload) and a **Chat** (real-time Server-Sent Events streaming).
3. **Delivers Pharmacology & Kinesiology Guidance**:
   - **Pharmacology (`CHINTU · PHARMA` / `flower`)**: Streams clinical medication and supplement protocols, including OTC fever guidance (e.g., Paracetamol / Dolo-650 / Calpol / Crocin), dosage ceilings, contraindications, and Indian retail prices in INR (`₹`).
   - **Kinesiology (`GOLU · KINESIS` / `square`)**: Generates structured 7-day exercise and mobility splits (Zone 2 mitochondrial conditioning, resistance training for GLUT-4 glucose clearance, and recovery).
4. **Scouts Nearby Specialists & Actuates Appointments**:
   - **Concierge (`BUNTY · DISPATCH` / `ghost`)**: Geocodes the patient's city via OpenStreetMap Nominatim, discovers nearby specialists matched to flagged conditions, dispatches consultation request emails via Gmail, and creates Google Calendar events.

---

## 2. High-Level Architecture & Deployment Topology

```mermaid
flowchart LR
    User["User Browser (nippun-xdbi.vercel.app)"] -->|"Vite + React SPA / Zustand"| FE["Frontend (Vercel)"]
    FE -->|"REST + SSE Stream (/api/v1/*)"| BE["FastAPI Backend (Render / Uvicorn)"]
    BE -->|"Async SQLAlchemy (asyncpg / aiosqlite)"| DB[("Neon Serverless PostgreSQL")]
    BE -->|"X-Internal-Proxy-Secret / Round-Robin"| CF["Cloudflare Worker Gemini Key Proxy"]
    CF -->|"HTTPS generativelanguage.googleapis.com"| GM["Google Gemini API (Multi-Key Pool)"]
    BE -->|"Nominatim Geocoding"| OSM["OpenStreetMap Places Service"]
    BE -->|"OAuth / Sandbox"| GW["Gmail and Google Calendar APIs"]
```

### Module & Dependency Map

```mermaid
flowchart TD
    subgraph FE["Frontend (frontend/src/)"]
        APP["App.tsx"] --> STAGE["A24HealthcareStage.tsx"]
        STAGE --> AVATAR["BotAvatarCanvas.tsx (4 Plush Avatars)"]
        STAGE --> DRAWER["AgentWorkspaceDrawer.tsx"]
        STAGE --> AUTHMODAL["AuthModal.tsx"]
        DRAWER --> STORE["useHealthcareStore.ts (Zustand)"]
        AVATAR --> STORE
    end

    subgraph BE["Backend (backend/app/)"]
        MAIN["main.py (FastAPI)"] --> R_AUTH["routes_auth.py"]
        MAIN --> R_REP["routes_reports.py"]
        MAIN --> R_CHAT["routes_chat.py"]
        MAIN --> R_APP["routes_appointments.py"]
        MAIN --> R_HLTH["routes_health.py"]

        R_REP --> A_CLOVER["report_parser.py (CLOVER)"]
        R_CHAT --> A_CLOVER
        R_CHAT --> A_FLOWER["clinical_advisor.py (FLOWER)"]
        R_CHAT --> A_SQUARE["kinesiology_advisor.py (SQUARE)"]
        R_CHAT --> A_GHOST["doctor_discovery.py (GHOST)"]
        R_APP --> A_GHOST

        A_CLOVER --> S_GEM["gemini_client.py"]
        A_FLOWER --> S_GEM
        A_SQUARE --> S_GEM
        A_GHOST --> S_PLC["places_service.py"]
        A_GHOST --> S_GML["gmail_service.py"]
        A_GHOST --> S_GCAL["gcal_service.py"]
    end

    STORE -->|"HTTPS REST + SSE"| MAIN
    S_GEM -->|"Proxy / Direct"| CFW["cloudflare-proxy/src/index.ts"]
```

### Deployment Targets
* **Frontend (`frontend/`)**: Deployed on **Vercel** (`framework: "vite"`, `outputDirectory: "dist"`, rewrite `/(.*) -> /index.html`).
* **Backend (`backend/`)**: Configured for **Render** via `render.yaml` (`python 3.11.9`, `uvicorn app.main:app --host 0.0.0.0 --port $PORT`, `rootDir: backend`).
* **LLM Proxy (`cloudflare-proxy/`)**: Deployed as a **Cloudflare Worker** (`a24-gemini-key-proxy` in `wrangler.toml`) managing a pool of `GEMINI_API_KEYS`.
* **Database**: **Neon Serverless PostgreSQL** (via `postgresql+asyncpg://`) with automatic `ssl=require` normalization in `backend/app/core/database.py` and local SQLite support (`aiosqlite`).

---

## 3. Repository Structure & File Inventory

```text
a24-healthcare/
├── README.md                              # Architecture diagram & local quickstart
├── PROJECT_SPEC.md                        # Master specification of frontend, backend, proxy & 4 agents
├── BACKEND_SPEC.md / FRONTEND_SPEC.md     # Detailed component specifications
├── FRONTEND_A24_AVATAR_SPEC.md            # BotAvatar visual & stage specification
├── DEPLOYMENT_GUIDE.md                    # Production deployment instructions
├── TASK_ROADMAP.md                        # Development milestones
├── render.yaml                            # Render web service configuration
├── main.py                                # Root entrypoint helper
│
├── cloudflare-proxy/
│   ├── src/index.ts                       # Cloudflare Worker: Gemini key rotation, blacklisting & failover
│   ├── wrangler.toml                      # Worker config & environment bindings
│   ├── package.json                       # Wrangler/TypeScript dependencies
│   └── tsconfig.json
│
├── backend/
│   ├── requirements.txt                   # FastAPI, SQLAlchemy, asyncpg, httpx, PyPDF2, Google APIs
│   ├── Procfile                           # Process startup command
│   ├── .env.example                       # Environment variable template
│   └── app/
│       ├── main.py                        # FastAPI app, CORS, lifespan DB init, router mounting
│       ├── core/
│       │   ├── config.py                  # Pydantic Settings (.env loader, CORS, proxy & Gemini config)
│       │   ├── database.py                # Async SQLAlchemy engine builder (Neon PostgreSQL / SQLite)
│       │   ├── security.py / cloudflare_client.py
│       ├── models/
│       │   └── schema.py                  # ORM models: User, MedicalReport, HealthPlan, Appointment, AgentMessage
│       ├── api/
│       │   ├── routes_health.py           # GET /api/v1/health (DB & agent status)
│       │   ├── routes_auth.py             # POST /api/v1/auth/signup, /login
│       │   ├── routes_reports.py          # POST /api/v1/reports/upload, GET /api/v1/reports/latest
│       │   ├── routes_chat.py             # POST /api/v1/chat/stream (SSE multi-agent router)
│       │   └── routes_appointments.py     # POST/GET /api/v1/appointments/scout, /book, list
│       ├── agents/
│       │   ├── base.py                    # BaseAgent & AgentResponse Pydantic model
│       │   ├── report_parser.py           # CLOVER // INGEST (Vision + PyPDF2 + Regex + Condition derivation)
│       │   ├── clinical_advisor.py        # FLOWER // RX GUIDE (Pharmacology & fever OTC protocols)
│       │   ├── kinesiology_advisor.py     # SQUARE // KINESIS (7-day exercise & rehab split)
│       │   └── doctor_discovery.py        # GHOST // DISPATCH (Specialist scout, Gmail & GCal actuators)
│       └── services/
│           ├── auth_service.py            # Salted SHA-256 password hashing & session token generator
│           ├── gemini_client.py           # Proxy-first Gemini client with direct multi-key & model failover
│           ├── places_service.py          # OpenStreetMap Nominatim geocoding + specialist directory
│           ├── gmail_service.py           # Gmail API OAuth sender + sandbox mode fallback
│           └── gcal_service.py            # Google Calendar API inserter + calendar.google.com template URL
│
└── frontend/
    ├── index.html                         # Entry HTML ("A24 // Autonomous Multi-Agent Healthcare Platform")
    ├── package.json                       # React 18, Zustand 5, bot-avatars, lucide-react, react-markdown
    ├── vercel.json                        # Vite SPA deployment & rewrite rules
    ├── vite.config.ts / tailwind.config.js / tsconfig.json
    ├── public/
    │   ├── fonts/                         # PPEiko-Regular, PPMuseum-Regular, PPNeueMontreal-Medium, grid-tile.svg
    │   └── textures/noise.avif            # A24 film grain texture overlay
    └── src/
        ├── App.tsx                        # Renders A24HealthcareStage
        ├── store/useHealthcareStore.ts    # Central Zustand state, API calls, SSE stream parser & auth
        ├── lib/bot-avatar/                # Custom BotAvatarCanvas, plushShader, avatarTypes
        └── components/
            ├── stage/
            │   ├── A24HealthcareStage.tsx # Main viewport, AGENTS registry & avatar stage
            │   └── AvatarStageCard.tsx    # Individual stage card rendering
            ├── drawer/
            │   └── AgentWorkspaceDrawer.tsx # 54vw slide-over drawer (Console + Chat modes, upload, booking)
            └── layout/
                ├── AuthModal.tsx          # Login / Signup modal
                ├── EditorialSpecTable.tsx # Editorial typography spec table
                └── GrainOverlay.tsx       # Film grain overlay
```

---

## 4. The Four Specialized Healthcare Agents

Each agent has a distinct identity on the frontend stage (`frontend/src/components/stage/A24HealthcareStage.tsx`) and a dedicated backend module (`backend/app/agents/`):

| Agent ID | Frontend Display Name | Backend Persona | Avatar Type & Color | Primary Responsibilities |
| :--- | :--- | :--- | :--- | :--- |
| `triage` | **KITTU · INGEST** | `CLOVER // INGEST` ([report_parser.py](file:///c:/Users/91638/Desktop/a24-healthcare/backend/app/agents/report_parser.py)) | `clover` (`#2563eb`, round glasses + beanie) | PDF/Image lab report ingestion, multimodal Gemini Vision OCR, regex biomarker extraction (`24` lab patterns), abnormal flagging, and derived clinical conditions. |
| `pharma` | **CHINTU · PHARMA** | `FLOWER // RX GUIDE` ([clinical_advisor.py](file:///c:/Users/91638/Desktop/a24-healthcare/backend/app/agents/clinical_advisor.py)) | `flower` (`#16a34a`, beret + bow tie) | Pharmacology & supplement guidance, OTC fever protocol (Paracetamol/Dolo-650/Calpol/Crocin), dosage limits, Indian retail INR (`₹`) pricing, and contraindication warnings. |
| `kinesio` | **GOLU · KINESIS** | `SQUARE // KINESIS` ([kinesiology_advisor.py](file:///c:/Users/91638/Desktop/a24-healthcare/backend/app/agents/kinesiology_advisor.py)) | `square` (`#db2777`, headphones + shades) | 7-day biomechanics & exercise prescriptions: Zone 2 mitochondrial cardio, resistance training for GLUT-4 glucose uptake, mobility/spinal decompression, and outdoor sunlight Vitamin D synthesis. |
| `concierge` | **BUNTY · DISPATCH** | `GHOST // DISPATCH` ([doctor_discovery.py](file:///c:/Users/91638/Desktop/a24-healthcare/backend/app/agents/doctor_discovery.py)) | `ghost` (`#0284c7`, round glasses + bow tie) | City geocoding, specialist discovery matched to flagged conditions, automated Gmail consultation dispatch, and Google Calendar event insertion. |

---

## 5. Deep Dive: How Each Subsystem Works

#### BotAvatar State Machine

```mermaid
stateDiagram-v2
    [*] --> default
    default --> working: "SSE agent_state = working"
    working --> default: "SSE agent_state = default / done"
    default --> sleeping: "User toggles sleep"
    sleeping --> default: "User wakes agent"
    working --> poke: "SSE agent_poke (e.g. booking confirmed)"
    poke --> default: "Animation completes"
```

### 5.1. Medical Report Ingestion & Biomarker Extraction

```mermaid
flowchart TD
    UP["POST /api/v1/reports/upload (PDF / Image)"] --> EXT["Extract text with PyPDF2 + Base64 bytes"]
    EXT --> T1["Tier 1: Gemini Multimodal Vision + Text (JSON)"]
    T1 -->|"Valid biomarkers"| COND["derive_conditions_from_biomarkers()"]
    T1 -->|"Empty / Error"| T2["Tier 2: Heuristic Regex (COMMON_LAB_PATTERNS)"]
    T2 -->|"Matches found"| COND
    T2 -->|"No matches"| T3["Tier 3: Safe Empty Biomarkers (No Fabrication)"]
    T3 --> SAVE
    COND --> SAVE["Save MedicalReport in Neon DB (scoped by username)"]
```
Implemented in `backend/app/api/routes_reports.py` and `backend/app/agents/report_parser.py`:
1. **Upload (`POST /api/v1/reports/upload`)**:
   - Accepts a `multipart/form-data` file (`PDF`, `PNG`, `JPG`, or text) and optional `username`.
   - For `.pdf` files, extracts text page-by-page using `PyPDF2.PdfReader`.
   - Encodes raw file bytes (if `< 18 MB`) as Base64 `inline_data` (`application/pdf`, `image/jpeg`, or `image/png`) for multimodal Gemini Vision parsing.
2. **Three-Tier Parsing Strategy**:
   - **Tier 1 (Gemini Multimodal Vision + Text)**: Prompts Gemini with `json_output=True` to extract `patient_name`, `report_date`, `panel_type`, `biomarkers[]`, `abnormal_flags[]`, and `clinical_summary`.
   - **Tier 2 (Heuristic Regex Fallback)**: If Gemini fails or returns no biomarkers, `extract_biomarkers_from_text()` scans lines against `COMMON_LAB_PATTERNS` (covering Hemoglobin, RBC, WBC, Platelets, Fasting/PP Glucose, HbA1c, Lipid Panel, Vitamin D, Vitamin B12, Creatinine, Urea, Uric Acid, SGPT/SGOT, Bilirubin, ALP, TSH, Calcium, Iron, Ferritin) and computes `NORMAL`/`LOW`/`HIGH` flags from reference ranges.
   - **Tier 3 (Safe Empty Result)**: Never fabricates synthetic abnormal biomarkers for an unreadable user upload; returns an empty `biomarkers` array with a clear message.
3. **Condition Derivation (`derive_conditions_from_biomarkers`)**:
   - Automatically maps flagged biomarkers to clinical conditions and required specialists:
     - High Glucose / HbA1c → *Impaired Fasting Glucose (Prediabetic Spectrum)* → **Endocrinologist & Diabetologist**
     - Low Vitamin D → *Severe Hypovitaminosis D* → **Consultant Physician & Clinical Nutritionist**
     - High LDL / Total Cholesterol → *Atherogenic Dyslipidemia & Elevated LDL* → **Cardio-Metabolic Specialist**
     - Low Hemoglobin / RBC → *Mild Microcytic / Borderline Anemia* → **Consultant Physician & Hematologist**
4. **User Isolation**:
   - Reports are stored in `medical_reports` keyed by `username`. Uploading a new report deletes previous reports for that `username`, ensuring `GET /api/v1/reports/latest?username=...` only returns that user's data.

### 5.2. Real-Time Multi-Agent Chat & SSE Streaming

```mermaid
sequenceDiagram
    participant U as User
    participant Z as useHealthcareStore (Zustand)
    participant API as FastAPI /api/v1/chat/stream
    participant AG as Active Agent + GeminiClient
    participant UI as BotAvatarCanvas + Drawer

    U->>Z: Send message in Chat
    Z->>API: POST /chat/stream (message, active_agent, location, biomarkers)
    API-->>Z: SSE event: agent_state (working)
    Z->>UI: Animate active BotAvatar
    API->>API: Resolve location & latest DB biomarkers
    API->>API: Route Intent (Ghost / Square / Flower / Clover)
    opt Tool Execution
        API-->>Z: SSE event: tool_result (doctor_list / workout_plan / pharma_advice)
        Z->>UI: Render structured cards in Console/Chat
    end
    loop Streaming Tokens
        AG-->>API: Token chunk
        API-->>Z: SSE event: token (text)
        Z->>UI: Append markdown to messagesByAgent
    end
    API-->>Z: SSE event: agent_state (default) + done
    Z->>UI: Reset BotAvatar to idle
```
Implemented in `backend/app/api/routes_chat.py` (`POST /api/v1/chat/stream`) and consumed by `frontend/src/store/useHealthcareStore.ts`:
1. **Context Resolution**:
   - Maps `active_agent` (`triage`/`pharma`/`kinesio`/`concierge`) to the internal avatar (`clover`/`flower`/`square`/`ghost`).
   - Extracts city/location from the user's message via regex (or defaults to `Gorakhpur, Uttar Pradesh`).
   - Loads biomarkers from the request payload, or queries the latest `MedicalReport` in the DB, or falls back to `_fallback_parse()`.
2. **SSE Event Lifecycle**:
   - `event: agent_state` (`{"agent": "<avatar>", "state": "working"}`) → Triggers the 2D canvas avatar's active working animation.
   - **Intent Routing**:
     - **Intent A (Doctor Scout / Booking)**: Triggered when `ghost` is active or message mentions `doctor`, `specialist`, `book`, `appointment`, `clinic`, `calendar`, `schedule`, `location`. Either scouts specialists (`tool_result: doctor_list`) or dispatches Gmail + Calendar booking (`agent_poke` + `tool_result: booking_confirmed`).
     - **Intent B (Kinesiology)**: Triggered when `square` is active or message mentions exercise/mobility/rehab keywords. Emits `tool_result: workout_plan` and streams a tailored biomechanics response via Gemini.
     - **Intent C (Pharmacology)**: Triggered when `flower` is active or message mentions medicine/rx/supplement/fever/pain/dosage/price keywords. Emits `tool_result: pharma_advice` and streams clinical pharmacology guidance with Indian brands and INR pricing.
     - **Intent D (Triage)**: Default `clover` triage stream incorporating the patient's extracted biomarkers and report summary.
   - `event: token` (`{"text": "..."}`) → Appends streamed markdown chunks into `messagesByAgent[activeAgent]`.
   - `event: agent_state` (`{"agent": "<avatar>", "state": "default"}`) & `event: done` → Returns avatar to idle state.

### 5.3. Resilient Gemini Key Rotation & Failover

```mermaid
flowchart TD
    REQ["Backend GeminiClient Request"] --> CHK{"Proxy enabled and reachable?"}
    CHK -->|"Yes"| CF["Cloudflare Worker (src/index.ts)"]
    CHK -->|"No / Failed"| DIR["Direct Gemini Fallback (gemini_client.py)"]

    CF --> AUTH{"Valid X-Internal-Proxy-Secret?"}
    AUTH -->|"No"| E401["401 Unauthorized"]
    AUTH -->|"Yes"| PICK["Pick next key via round-robin queueIndex"]
    PICK --> CALL["POST generativelanguage.googleapis.com"]
    CALL -->|"200 OK"| OK["Stream / Return Response + X-Proxy-Active-Key"]
    CALL -->|"400 / 403 / API_KEY_INVALID"| BLK["Blacklist key and try next key immediately"]
    CALL -->|"429 / 500 / 503 / 504"| WAIT["Jitter backoff (60 + attempt*40 ms) and try next key"]
    BLK --> PICK
    WAIT --> PICK

    DIR --> MOD["Model Cascade: gemini-3.5-flash -> gemini-3.8-flash -> gemini-2.5-flash"]
```
Implemented across two layers:
1. **Cloudflare Worker Proxy (`cloudflare-proxy/src/index.ts`)**:
   - Exposes `GET /health` and `/queue-status` for pool telemetry (`total_keys_in_pool`, `active_healthy_keys`, `blacklisted_keys_count`).
   - Authenticates requests using `X-Internal-Proxy-Secret` (or `Bearer` token).
   - Rotates across `GEMINI_API_KEYS` using a round-robin `queueIndex`:
     - **Key Errors (`400`, `403`, `API_KEY_INVALID`, `PERMISSION_DENIED`)**: Adds the key to `blacklistedKeys` and immediately tries the next key.
     - **Busy / Quota (`429`, `500`, `503`, `504`, `RESOURCE_EXHAUSTED`, `Overloaded`)**: Applies progressive jitter (`60 + attempt * 40` ms) and retries with the next key.
2. **Backend Client (`backend/app/services/gemini_client.py`)**:
   - Attempts the Cloudflare proxy first (when `proxy_url` is not `127.0.0.1` and has not failed).
   - On proxy failure or local dev, hot-reloads `GEMINI_API_KEYS` / `GEMINI_DIRECT_API_KEY` from `.env` and rotates directly against `generativelanguage.googleapis.com` across candidate models (`gemini-3.5-flash`, `gemini-3.8-flash`, `gemini-2.5-flash`) for both `generate_content()` and `stream_generate_content()`.

### 5.4. Specialist Discovery & Google Workspace Actuation

```mermaid
sequenceDiagram
    participant U as User / BUNTY (Ghost)
    participant API as routes_appointments.py
    participant PLC as places_service.py
    participant GML as gmail_service.py
    participant GCAL as gcal_service.py
    participant DB as Neon PostgreSQL

    U->>API: POST /appointments/scout (specialty, city)
    API->>PLC: search_specialists()
    PLC->>PLC: Shortcut or Nominatim Geocode
    PLC-->>U: Matched Doctors + Conditions + Ratings

    U->>API: POST /appointments/book (doctor, clinic, time)
    API->>GML: send_booking_request_email()
    alt Live OAuth Token
        GML-->>API: Live Gmail API thread_id
    else Sandbox Mode
        GML-->>API: Simulated thread_id
    end
    API->>GCAL: schedule_event()
    alt Live OAuth Token
        GCAL-->>API: Live Google Calendar event_id + html_link
    else Sandbox Mode
        GCAL-->>API: Direct calendar.google.com TEMPLATE URL
    end
    API->>DB: Insert Appointment row
    API-->>U: Return email + calendar + appointment_id
```
* **Geocoding & Places (`backend/app/services/places_service.py`)**:
  - Uses fast shortcuts for Gorakhpur, Lucknow, Delhi, and Varanasi, and queries `nominatim.openstreetmap.org/search` for any other city.
  - Returns specialist profiles (name, clinic, specialty, address, rating, distance, email, phone, `matched_condition`, `matched_reason`).
* **Gmail Dispatch (`backend/app/services/gmail_service.py`)**:
  - If `oauth_tokens["access_token"]` is present, uses `googleapiclient.discovery.build("gmail", "v1")` to send a MIME consultation request email.
  - Otherwise, runs in `sandbox_simulated` mode, returning a simulated `thread_id` and `message_id` for safe demonstration.
* **Google Calendar (`backend/app/services/gcal_service.py`)**:
  - If `oauth_tokens["access_token"]` is present, inserts a 45-minute event into the user's `primary` calendar via Calendar API `v3`.
  - Otherwise, constructs a valid `https://calendar.google.com/calendar/render?action=TEMPLATE&...` 1-click calendar link.

### 5.5. Authentication & Security

```mermaid
sequenceDiagram
    participant U as User (AuthModal)
    participant ST as useHealthcareStore
    participant API as routes_auth.py
    participant SEC as auth_service.py
    participant DB as Neon PostgreSQL (users)

    U->>ST: Submit username + password
    ST->>API: POST /auth/signup or /auth/login
    API->>SEC: hash_password() / verify_password() (Salted SHA-256)
    API->>DB: Insert or Query User
    API->>SEC: generate_session_token()
    API-->>ST: Return username, full_name, token
    ST->>ST: Persist to localStorage (healthcare_auth_user)
    ST->>API: GET /reports/latest?username=...
```
* `backend/app/api/routes_auth.py` & `backend/app/services/auth_service.py`:
  - `POST /api/v1/auth/signup`: Validates username (`>= 3` chars) and password (`>= 4` chars), checks uniqueness in `users`, hashes password with salted SHA-256 (`SECRET_SALT`), stores user in Neon PostgreSQL, and returns a bearer session token (`usr_<username>_<hex>`).
  - `POST /api/v1/auth/login`: Verifies credentials against `users.password_hash` and returns user metadata + token.
  - Frontend persists `AuthUser` in `localStorage` under `healthcare_auth_user`.

---

## 6. Complete Backend API Reference

All routes are mounted in `backend/app/main.py` under `/api/v1`:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Root metadata (title, tagline, version, author, DB info) |
| `GET` | `/api/v1/health` | Checks DB connectivity (`SELECT 1`), proxy URL, and active agent registry |
| `POST` | `/api/v1/auth/signup` | Registers a new user in `users` table |
| `POST` | `/api/v1/auth/login` | Authenticates user and returns session token |
| `POST` | `/api/v1/reports/upload` | Uploads PDF/Image lab report, runs Clover parser, saves to `medical_reports` |
| `GET` | `/api/v1/reports/latest` | Fetches latest `MedicalReport` scoped to `username` |
| `POST` | `/api/v1/chat/stream` | Streams SSE events (`agent_state`, `token`, `tool_result`, `agent_poke`, `done`) |
| `POST` | `/api/v1/appointments/scout` | Scouts specialists by `specialty`, `city`, and optional coordinates |
| `GET` | `/api/v1/appointments/scout` / `/doctors` | Query-param specialist discovery |
| `POST` | `/api/v1/appointments/book` | Dispatches Gmail request, locks Google Calendar event, saves `Appointment` |
| `GET` | `/api/v1/appointments` | Lists up to 10 recent appointments ordered by `created_at` desc |

---

## 7. Database Schema (`backend/app/models/schema.py`)

```mermaid
erDiagram
    USERS ||--o{ MEDICAL_REPORTS : "owns"
    USERS ||--o{ HEALTH_PLANS : "owns"
    USERS ||--o{ APPOINTMENTS : "books"
    USERS ||--o{ AGENT_MESSAGES : "sends"
    MEDICAL_REPORTS ||--o{ HEALTH_PLANS : "informs"

    USERS {
        string username PK
        string password_hash
        string full_name
        string email
        json google_oauth_tokens
        datetime created_at
    }
    MEDICAL_REPORTS {
        guid id PK
        string username FK
        string file_name
        text raw_text
        json extracted_biomarkers
        datetime uploaded_at
    }
    HEALTH_PLANS {
        guid id PK
        string username FK
        guid report_id FK
        json medications_advice
        json exercise_protocol
        boolean disclaimer_acknowledged
        datetime created_at
    }
    APPOINTMENTS {
        guid id PK
        string username FK
        string doctor_name
        string specialty
        string clinic_address
        string doctor_email
        string status
        string gmail_thread_id
        string gcal_event_id
        datetime scheduled_time
        datetime created_at
    }
    AGENT_MESSAGES {
        guid id PK
        string username FK
        guid session_id
        string agent_type
        text content
        json tool_calls
        datetime created_at
    }
```

Uses a custom `GUID` `TypeDecorator` (native `UUID` on PostgreSQL, `CHAR(36)` on SQLite):

1. **`users`**: `username` (PK, `String(64)`), `password_hash`, `full_name`, `email`, `google_oauth_tokens` (JSON), `created_at`
2. **`medical_reports`**: `id` (PK, `GUID`), `username` (FK → `users.username` CASCADE), `file_name`, `raw_text`, `extracted_biomarkers` (JSON), `uploaded_at`
3. **`health_plans`**: `id` (PK, `GUID`), `username` (FK), `report_id` (FK → `medical_reports.id` SET NULL), `medications_advice` (JSON), `exercise_protocol` (JSON), `disclaimer_acknowledged`, `created_at`
4. **`appointments`**: `id` (PK, `GUID`), `username` (FK), `doctor_name`, `specialty`, `clinic_address`, `doctor_email`, `status`, `gmail_thread_id`, `gcal_event_id`, `scheduled_time`, `created_at`
5. **`agent_messages`**: `id` (PK, `GUID`), `username` (FK), `session_id` (`GUID`), `agent_type`, `content`, `tool_calls` (JSON), `created_at`

---

## 8. Local Development Quickstart

1. **Cloudflare Gemini Proxy (`cloudflare-proxy/`)**:
   ```bash
   cd cloudflare-proxy
   npm install
   npm run dev   # http://127.0.0.1:8787
   ```
2. **FastAPI Backend (`backend/`)**:
   ```bash
   cd backend
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   uvicorn app.main:app --reload --port 8000
   ```
   Swagger UI: `http://localhost:8000/docs`
3. **Vite + React Frontend (`frontend/`)**:
   ```bash
   cd frontend
   npm install
   npm run dev   # http://localhost:3000
   ```

---

## 9. Environment Variables (`.env.example`)

### Backend ([backend/.env.example](file:///c:/Users/91638/Desktop/a24-healthcare/backend/.env.example))
```env
# Environment Configuration for A24 Healthcare Multi-Agent Backend
PROJECT_NAME="A24 Multi-Agent Healthcare Platform"
ENVIRONMENT="development"
DEBUG=true

# Neon PostgreSQL connection string (Async SQLAlchemy asyncpg)
# Format: postgresql+asyncpg://<user>:<password>@<ep-project-id>.pooler.neon.tech/<dbname>?ssl=require
DATABASE_URL="sqlite+aiosqlite:///./a24_healthcare.db"
# Replace with your Neon connection string in production:
# NEON_DATABASE_URL="postgresql+asyncpg://user:pass@ep-cool-fog-123456.us-east-2.aws.neon.tech/neondb?ssl=require"

# Cloudflare Gemini Key Proxy
CLOUDFLARE_GEMINI_PROXY_URL="http://127.0.0.1:8787"
INTERNAL_PROXY_SECRET="a24-healthcare-internal-key-secret-2026"

# Fallback Direct Gemini Key (if Cloudflare proxy is offline during local test)
GEMINI_DIRECT_API_KEY=""

# Google Workspace / OAuth Credentials (optional; fallback mock simulator runs if absent)
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""
GOOGLE_REDIRECT_URI="http://localhost:8000/api/v1/auth/google/callback"
GMAIL_SENDER_EMAIL="concierge@a24med.ai"

# CORS origins
CORS_ORIGINS="http://localhost:5173,http://localhost:3000,http://127.0.0.1:5173"
```

> Note: `backend/app/services/gemini_client.py` also supports `GEMINI_API_KEYS` (comma-separated pool) and `GEMINI_MODEL` (default `gemini-3.5-flash`).

### Frontend ([frontend/.env.example](file:///c:/Users/91638/Desktop/a24-healthcare/frontend/.env.example))
```env
# Backend API URL (pointing to your Render deployment)
# Example: https://a24-healthcare-backend.onrender.com
VITE_API_URL=http://localhost:8000
```

### Cloudflare Worker ([cloudflare-proxy/wrangler.toml](file:///c:/Users/91638/Desktop/a24-healthcare/cloudflare-proxy/wrangler.toml))
```toml
[vars]
INTERNAL_PROXY_SECRET = "a24-healthcare-internal-key-secret-2026"
GEMINI_API_KEYS = "" # Comma-separated pool of Gemini API keys
```
