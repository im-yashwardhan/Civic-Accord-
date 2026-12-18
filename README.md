# Civic Accord

**Transparent Systems. Stronger Communities.**

Civic Accord is a role-based civic complaint resolution and accountability web application where field officers cannot unilaterally close complaints. Instead, an officer proposes a resolution with photo proof, the reporting resident confirms or disputes it within a 72-hour window, and contested cases escalate to a supervisor for a binding, reasoned ruling. Every state change is recorded in a SHA-256 hash-chained, append-only audit ledger, and uploaded photos are screened in the browser (plus an optional server-side check) for AI-generated imagery and EXIF metadata.

---

## Features

- **Role-Based Consoles** (`src/App.jsx`): Separate views for **Residents** (`CitizenView.jsx`), **Field Officers** (`OfficerView.jsx`), and **Supervisors** (`SupervisorView.jsx`) with role checks on every route and action.
- **Accountability Workflow & 72h Timers** (`src/civicLedger.js`): Enforces `SUBMITTED → RESOLUTION_PROPOSED → CONTESTED / CITIZEN_CONFIRMED / UNCONTESTED_CLOSURE → REWORK_ORDERED / REVIEWER_CLOSED`, with automatic 72-hour uncontested closure and SLA countdowns.
- **Tamper-Evident Audit Ledger** (`src/civicLedger.js`, `supabase/schema.sql`): Append-only SHA-256 hash-chained events with client-side integrity verification (`verifyLedger`) and a PostgreSQL chain guard trigger.
- **In-Browser AI Photo Detection** (`src/aiDetector.js`, `public/models/civic-ai-detector.onnx`): Offline MobileNetV2 + logistic-regression (`src/aiHead.json`) classifier running via `onnxruntime-web` (`1.20.1`), plus an optional Supabase Edge Function (`detect-ai-image`) for Hive / NVIDIA NIM / Sightengine.
- **EXIF Preservation & Upload Guardrails** (`src/imageCheck.js`, `src/photoGuard.js`): Preserves camera, timestamp, and GPS metadata during JPEG compression, checks location distance, and suspends accounts after repeated AI-photo warnings.
- **Offline-First with Optional Supabase Sync** (`src/supabase.js`): Runs locally via `localStorage` with synthetic SVG seed cases (`src/seedArt.js`), or syncs live across devices with Supabase Auth/RPCs and Realtime.

---

## Tech Stack

| Layer | Technologies Used |
|---|---|
| **Frontend** | JavaScript (ES Modules), React `18.3.1`, React DOM `18.3.1` |
| **Build & Styling** | Vite `5.4.11`, `@vitejs/plugin-react` `4.3.4`, Tailwind CSS `3.4.17`, PostCSS `8.4.49`, Autoprefixer `10.4.20` |
| **In-Browser ML** | ONNX Runtime Web (`ort.min.js` / WASM `1.20.1`), MobileNetV2 ONNX feature extractor + Logistic Regression head (`aiHead.json`) |
| **Backend (Optional)** | Supabase (`@supabase/supabase-js` `2.45.4`), PostgreSQL (`pgcrypto`, PL/pgSQL triggers & RLS), Supabase Realtime, Deno Edge Functions (TypeScript) |
| **External AI APIs (Optional)** | Hive AI-Generated Image Detection, NVIDIA NIM (Hive), Sightengine |
| **Model Training (`training/`)** | Python 3, `onnx`, `onnxruntime`, `numpy`, `pillow`, `scikit-learn` |

---

## Project Structure

```text

├── README.md                          # Workspace documentation
└── Civic-Accord/
    ├── package.json                   # Scripts and npm dependencies
    ├── .env.example                   # Optional Supabase env variable template
    ├── index.html                     # Vite HTML entry point
    ├── public/
    │   ├── models/                    # civic-ai-detector.onnx model
    │   └── ort/                       # onnxruntime-web JS & WASM files
    ├── src/
    │   ├── App.jsx                    # Auth screen, hash routing, role guard
    │   ├── CitizenView.jsx            # Resident complaint & verification UI
    │   ├── OfficerView.jsx            # Officer resolution proposal UI
    │   ├── SupervisorView.jsx         # Supervisor dispute ruling & audit UI
    │   ├── civicLedger.js             # State machine, hash chain, ledger hook
    │   ├── aiDetector.js & aiHead.json# In-browser ONNX AI-image detector
    │   ├── imageCheck.js & photoGuard.js # EXIF/GPS parser & warning guardrails
    │   ├── accounts.js & supabase.js  # Account auth & optional Supabase client
    │   ├── shared.jsx & seedArt.js    # Shared UI components & synthetic SVG data
    ├── supabase/
    │   ├── schema.sql                 # Postgres tables, triggers, RPCs, RLS
    │   └── functions/detect-ai-image/ # Optional Hive / Sightengine Edge Function
    └── training/                      # Python scripts to rebuild aiHead.json
```

---

## Prerequisites & Installation

### Prerequisites
- **Node.js** `v18+` and **npm** (verified with Node `v24.22.1` and npm `11.19.1`)
- *(Optional)* **Supabase account** and **Supabase CLI** — only required if enabling multi-device cloud persistence and the server-side `detect-ai-image` Edge Function
- *(Optional)* **Python 3** with `onnx`, `onnxruntime`, `numpy`, `pillow`, and `scikit-learn` — only required if retraining the AI detector model in `Civic-Accord/training/`

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/im-yashwardhan/Civic-Accord-
npm install
```

### Optional Supabase Setup
1. Run `Civic-Accord/supabase/schema.sql` in your Supabase **SQL Editor**.
2. Copy `.env.example` to `.env` inside `Civic-Accord/` and add your keys:
   ```env
   VITE_SUPABASE_URL=https://YOUR-PROJECT-ID.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR-ANON-PUBLIC-KEY
   ```
3. Run the SQL setup script `Civic-Accord/supabase/schema.sql` in your Supabase **SQL Editor** to create the `residents`, `login_attempts`, `events`, and `photo_warnings` tables, RLS policies, RPCs, `events_chain_guard` trigger, and `supabase_realtime` publication.

---

## Usage

Run commands from inside `Civic-Accord/`:

### Start the Development Server
```bash
npm run dev      # Start local dev server (http://localhost:5173)
npm run build    # Build production bundle to dist/
npm run preview  # Preview production bundle locally
```

### Demo Logins

| Role | Credentials |
|---|---|
| **Resident** (Riya) | Mobile `9876543210`, PIN `1111` (or create a new resident account) |
| **Officer** (Officer Damodar) | PIN `2222` |
| **Supervisor** (Supervisor Patel) | PIN `3333` |

---

## License

No `LICENSE` file is currently included in this repository. © 2026 Team Omniverse.
