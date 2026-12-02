# LinkOps

### Industrial Knowledge Intelligence Operating System

> Connect. Ground. Comply. Operate.

LinkOps is a modern, enterprise-grade industrial knowledge intelligence platform. It bridges the gap between text-based standard operating procedures (SOPs), equipment data catalogs, compliance checks, and real-time SCADA telemetry, offering a single source of truth for industrial control rooms and operations teams.

---

## 1. Problem Statement
Industrial operations typically work across disconnected silos:
1.  **Tribal Knowledge & Static SOPs**: Operating manuals, regulatory documents, and guidelines are buried in giant PDFs and text logs.
2.  **Disconnected Telemetry**: Real-time SCADA sensor streams are stored in separate telemetry databases, isolated from text instructions.
3.  **Audit & Compliance Gaps**: Correlating live equipment values against manual threshold rules requires tedious manual checks, exposing operations to safety risks.

---

## 2. The LinkOps Solution
LinkOps resolves these silos with:
-   **Structured Ingestion**: Automatic chunking and vector indexing of industrial PDFs/manuals.
-   **Semantic Knowledge Search**: Natural-language lookup of guidelines powered by PostgreSQL and pgvector.
-   **Evidence-Grounded AI Copilot**: A RAG (Retrieval-Augmented Generation) chat assistant that answers operational questions, showing exact excerpts, confidence percentages, and file source citations.
-   **Live Telemetry Sockets**: Real-time sensor metrics (temperature, pressure, vibration, flow rate) updating dynamically via WebSockets.
-   **Automated Compliance Auditing**: Compares live telemetry against regulations defined in SOPs, returning compliance scores, violations, remediation lists, and logging them in a tamper-resistant Audit Ledger.

---

## 3. Core Workspace Screens Available
-   **Dashboard (Mission Control)**: High-level overview of system status, document uploads, active assets, and recent compliance alerts.
-   **Document Workspace**: Manage your library, upload PDFs/TXT files, and inspect processed vector chunks.
-   **Knowledge Search**: Semantic search interface with advanced top-k matching and similarity metrics.
-   **AI Copilot**: Multi-turn chat assistant with confidence visualization and source citation drawer.
-   **Telemetry Monitor**: Real-time sensor indicators with live WebSocket feed subscription and mock reading ingestion.
-   **Compliance Center**: Automation panel to evaluate telemetry against SOP rules and view the historical Audit Ledger.

---

## 4. Technology Stack
-   **Backend**: Python 3.10+, FastAPI, Pydantic v2, SQLAlchemy, Alembic, Pytest
-   **Frontend**: Next.js 15 (App Router), React 19, TypeScript, Zustand, Tailwind CSS, Lucide icons
-   **Backing Services**: PostgreSQL (with `pgvector`), Redis (caching and WebSocket PubSub), MinIO (object storage), Neo4j (asset graph data)

---

## 5. Architecture Overview
LinkOps is organized as a modular monorepo following Clean Architecture and Domain-Driven Design (DDD) principles:

```
├── backend/                  # FastAPI Application
│   ├── app/                  # Main code base
│   │   ├── core/             # Base settings, security, and utils
│   │   └── modules/          # Domain-driven features (auth, search, telemetry, compliance...)
│   └── alembic/              # Database migration history
├── frontend/                 # Next.js 15 App Router Frontend
│   ├── app/                  # Route files
│   ├── components/           # Reusable UI elements (cards, layout, badges)
│   ├── services/             # API and WebSocket client layers
│   └── store/                # Zustand client state management
└── scripts/                  # Demo launcher and database seeding utilities
```

---

## 6. Quick Demo Start (Local Launch)

Spin up the entire environment (Docker infrastructure, database migrations, data seeding, backend server, and frontend portal) using our automated launch utilities.

### Prerequisites
-   **Docker Desktop** installed and running.
-   **Node.js** (v18+) and **Python** (v3.10+) installed.

### Run Launcher Script

**Windows (PowerShell)**:
```powershell
.\scripts\start_demo.ps1
```
*(This automatically boots the backend and frontend servers in separate terminal windows).*

**Linux / macOS (Bash)**:
```bash
./scripts/start_demo.sh
```
*(This starts the backing services and seeds the DB. Follow the screen prompts to launch the backend and frontend).*

### Stop Demo
To stop and clean up all servers and containers, run:
```powershell
.\scripts\stop_demo.ps1
```

---

## 7. Demo Accounts & Credentials

| Role | Username | Password | Actions Allowed |
|---|---|---|---|
| **Admin** | `admin@linkops.local` | `AdminPassword123` | Full access, user management |
| **Engineer** | `engineer@linkops.local` | `EngineerPassword123` | Full operational access (upload, telemetry ingest, compliance checks) |
| **Viewer** | `viewer@linkops.local` | `ViewerPassword123` | Read-only access (write/ingest actions disabled in UI with banners) |

---

## 8. Verification & Test Status
-   **Backend Unit Tests**: Run `pytest app/tests/ -q` inside `backend/` — **233 tests passing** (100% success rate).
-   **Frontend Typecheck**: Run `npm run typecheck` inside `frontend/` — **0 compilation errors**.
-   **Production Build**: Run `npm run build` inside `frontend/` — **Success**.
-   **API Documentation**: Available at [http://localhost:8000/docs](http://localhost:8000/docs) when backend is active.

---

## 9. Future Roadmap
-   **Asset Graph Expansion**: Complete Neo4j dependency mapping for complex cascading risk analysis.
-   **Offline Edge Deployment**: Lightweight edge packages optimized for remote industrial gateways.
-   **Predictive Maintenance**: Integrate machine learning estimators forecasting equipment failures based on telemetry trends.
