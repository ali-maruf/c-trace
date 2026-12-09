<div align="center">

# 🌍 C-Trace

### Trace every tonne.

**Verifiable carbon MRV (measurement, reporting and verification) for Bangladeshi export factories.**
C-Trace turns paper utility bills and fuel receipts into verified, buyer-ready and bank-ready carbon reports, and proves real reductions with statistics, so factories can earn from cutting emissions.

[**🚀 Try the live demo →**](https://c-trace-xi.vercel.app)
<sub>A private sandbox with a fictional factory. No sign-up.</sub>

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![uv](https://img.shields.io/badge/uv-workspace-DE5FE9?style=flat-square)

📐 [Architecture](docs/ARCHITECTURE.md) · 🔌 [API](docs/API.md) · 🎤 [Pitch demo](docs/PITCH_DEMO.md) · 📄 [Submission](docs/SUBMISSION.md) · 🧠 [Model card](models/MODEL_CARD.md) · 🧭 [Decisions](docs/DECISIONS.md)

</div>

> ⚖️ **Core rule: the AI reads and explains; deterministic code calculates.** Every tonne carries an audit trail back to a source-document hash and a cited emission factor.

---

## 🎬 The 3-minute demo story

| | Step | What you see |
|:---:|---|---|
| 1️⃣ | **🧾 Extract & review** | 65 sample bills (gas, grid electricity, diesel; Jan 2025 – Oct 2026) are read automatically. C-Trace flags `2025-09_natural_gas.pdf`: the implied tariff is BDT 315/m³ instead of ~31.5, so it suggests the right quantity (amount ÷ the factory's median tariff). A human accepts it. |
| 2️⃣ | **🏭 Emissions** | Monthly Scope 1 and Scope 2 by source, intensity per piece, and a trace ledger that opens the original bill behind any tonne. |
| 3️⃣ | **🔍 Verify** | The C-Trace Verifier compares reported energy to what the factory *should* have used given production, weather and assets. Only the two planted problems are graded Low: the dropped digit and a missing diesel receipt. |
| 4️⃣ | **📉 Prove reduction** | An IPMVP Option C-style baseline regression proves the January 2026 boiler retrofit and the April 2026 solar install with 90% confidence intervals and BDT savings. |
| 5️⃣ | **📑 Reports** | One dataset produces three outputs (brand supplier disclosure, IFRS S2-aligned lender metrics, BSEC ESG section), as PDF and JSON, with methodology, factors and the trace ledger in the appendix. |

<table>
<tr>
<td><img src="docs/screenshots/1_extract.png" alt="Extract and review"><br><sub>🧾 Extract & review</sub></td>
<td><img src="docs/screenshots/2_emissions.png" alt="Emissions"><br><sub>🏭 Emissions</sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/3_verify.png" alt="Verify"><br><sub>🔍 Verify</sub></td>
<td><img src="docs/screenshots/4_reduction.png" alt="Prove reduction"><br><sub>📉 Prove reduction</sub></td>
</tr>
</table>

## 🚀 Quick start

⏱️ About 2 minutes. **No API key and no Docker needed.**

**You need:** `make`, plus [Node.js](https://nodejs.org/) for the web app. `make setup` installs [uv](https://docs.astral.sh/uv/) and Python 3.12 for you.

1. **Clone**
   ```bash
   git clone https://github.com/ali-maruf/c-trace.git
   cd c-trace
   ```
2. **Install** Python 3.12 and the pinned dependencies from `uv.lock`
   ```bash
   make setup
   ```
3. **Train** the C-Trace Verifier (~10 s; writes `models/MODEL_CARD.md`)
   ```bash
   make train
   ```
4. **Test** the core, database/API and Streamlit layers (starts a local Postgres automatically)
   ```bash
   make test
   ```
5. **Seed the demo factory**: 65 bills through upload → job → ledger
   ```bash
   make demo
   ```
6. **Start the API and the worker** (each in its own terminal)
   ```bash
   make api       # 👉 http://localhost:8000/docs  (get a token with: make dev-token)
   make worker    # processes new uploads
   ```
7. **Start the web app**
   ```bash
   cd apps/web && npm ci && npm run dev    # 👉 http://localhost:3000
   ```

> 🛟 **Offline fallback UI:** `make demo-streamlit`, then open <http://localhost:8501> and click **Load demo factory**.
> 🐳 **Prefer Docker?** `make compose-up` runs Postgres, the API, the worker and Streamlit.
> 📋 Run `make help` to see every target.

Without `DATABASE_URL`, development uses an embedded Postgres 16 + pgvector (pgserver) in `.pgdata/`.

## 🤖 Optional: AI extraction

Copy `.env.example` to `.env`, then choose one:

- 🟣 **Claude:** set `ANTHROPIC_API_KEY` to turn on Claude vision extraction (photos, scanned and Bangla bills) and LLM-written report narratives.
- 🆓 **Free alternative:** set `OPENAI_API_KEY` to an OpenRouter key. The default models are free on OpenRouter (`nvidia/nemotron-3.5-super-vl:free`, then `google/gemma-4-31b-it:free` as fallback). `CTRACE_OPENAI_MODEL` takes a comma-separated list, and `CTRACE_OPENAI_BASE_URL` points it at Groq, Cerebras or OpenAI. Nemotron reads images, so photo bills work; set `CTRACE_OPENAI_VISION=0` for a text-only model.

🛡️ Every LLM narrative must pass the C-Trace **number guard**: any figure that isn't in the verified data is rejected. The demo factory's 65 sample bills always use the deterministic parser, so the demo numbers never change.

## 🏗️ Architecture

Full diagrams and trust boundaries: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

```
bills (PDF / photo) ─► ctrace.extraction ─► human review ─► ctrace.calculate ─► ledger (trace_id, doc hash, factor, maths)
                         rules | Claude vision                                        │
production + profile ─────────────────────────────► ctrace.verify (GBM + IsolationForest + document rules) ─► confidence
                                                     ctrace.reduction (baseline regression, 90% PI) ─► verified tCO2e
                                                     ctrace.rag + ctrace.report (TF-IDF RAG, number guard) ─► PDF/JSON
```

The repo is a **uv workspace**:

| | Package | Role |
|---|---|---|
| 🧠 | `packages/ctrace` | Core library and the `ctrace.store` Postgres layer |
| 🔌 | `services/api` | FastAPI REST API |
| ⚙️ | `services/worker` | Job runner for extraction |
| 🖥️ | `apps/web` | Next.js web app |
| 🛟 | `apps/demo-streamlit` | Offline fallback UI |

<details>
<summary>📦 <b>Module reference</b></summary>

| Module | What it does |
|---|---|
| `packages/ctrace/ctrace/factors.py` | IPCC 2006 fuel factors + AR6 GWPs; Bangladesh grid intensity from Ember/OWID by year |
| `packages/ctrace/ctrace/extraction.py` | Offline parser (English + Bangla labels and digits) → one `BillRecord` schema; unit normalisation; tariff sanity check |
| `packages/ctrace/ctrace/extraction_llm.py`, `llm.py`, `prompts/` | Claude extraction: versioned prompt, strict schema, verbatim evidence, evidence check, cache, Haiku → Sonnet escalation, call log |
| `ml/eval_extraction.py`, `data/eval/bills/` | 36 labelled fictional bills (English, Bangla, photos, traps); field accuracy per method in the model card |
| `packages/ctrace/ctrace/calculate.py` | Deterministic ledger: every row keeps trace ID, document SHA-256, factor, source and the arithmetic |
| `packages/ctrace/ctrace/simulator.py` | Transparent factory energy simulator used to train and test the verifier |
| `packages/ctrace/ctrace/verify.py` | C-Trace Verifier: expected-energy models, per-period self-calibration, Isolation Forest, grading |
| `packages/ctrace/ctrace/pipeline.py` | Joins everything; gap and duplicate detection; tariff-based correction suggestions |
| `packages/ctrace/ctrace/reduction.py` | Measurement and verification of savings with prediction intervals |
| `packages/ctrace/ctrace/rag.py`, `ctrace/knowledge/kb.md` | Retrieval over C-Trace's own summaries of the GHG Protocol, IFRS S2, BSEC, Bangladesh Bank, IPMVP |
| `packages/ctrace/ctrace/report.py` | Report facts, narrative (template or LLM + number guard), branded PDF |
| `ml/train.py` | Trains, evaluates on held-out factories with injected errors, writes `MODEL_CARD.md` |
| `apps/demo-streamlit/streamlit_app.py` | Demo UI |
| `packages/ctrace/ctrace/store/` | Postgres: migrations, row-level security per organisation, job queue, ingest → ledger, review + audit log, demo seed |
| `infra/supabase/migrations/` | SQL schema (organisations, factories, documents, extractions, activity records, factors, ledger, …) |
| `services/api/ctrace_api/` | FastAPI `/v1`: factories, production, documents, jobs, review, ledger, summary, factors (see docs/API.md) |
| `services/worker/` | Runs extraction jobs from the Postgres `jobs` table |

</details>

## 📊 Data and honesty notes

- 🌐 **Public data used:** Our World in Data energy and CO2 datasets (Bangladesh grid carbon intensity from Ember, national emissions). Refresh them with `python scripts/fetch_public_data.py`. Climate TRACE Bangladesh facility data can be pulled with `python scripts/fetch_climate_trace.py` (needs internet) for facility benchmarking.
- 🧪 **Training data is simulated**, because no open factory-level energy dataset exists for Bangladesh. The assumptions are in `packages/ctrace/ctrace/simulator.py` and the limitations are in `models/MODEL_CARD.md`. Retrain on pilot data with `uv run python ml/train.py --data pilot.csv`.
- 🏷️ **The demo factory, its suppliers and its bills are fictional** and watermarked "SAMPLE".
- ⚠️ The Ember intensity is lifecycle-based. For statutory filings, use the official national grid emission factor and supplier-declared gas calorific values.

## ☁️ Deploy

### ▲ Vercel + Supabase (the hosted demo)

`vercel.json` defines two Services in one project: the web app (`apps/web`) and the API (repo root, `asgi.py`), with `/api/*` routed to the API ([docs/plans/phase-10.md](docs/plans/phase-10.md)).

1. 🗄️ Create a Supabase project (region South Asia / Mumbai) and copy *Connect → Session pooler* (URI, port 5432).
2. 🔗 Run `npx vercel link`, then add `DATABASE_URL` with `npx vercel env add DATABASE_URL production`, plus:
   `CTRACE_ENV=production`, `CTRACE_STORAGE=db`, `CTRACE_INLINE_JOBS=1`, `CTRACE_MIGRATE_ON_START=1`, `CTRACE_API_PREFIX=/api`, `CTRACE_DB_PREPARE=0`, `CTRACE_DB_POOL_MIN=0`, `CTRACE_DB_POOL_MAX=3`.
3. 🚀 Run `npx vercel deploy --prod`. Migrations and factor sync run on the first request; `/api/health` reports the database.
4. ➕ Optional: `ANTHROPIC_API_KEY` for Claude extraction and narratives (or the free `OPENAI_API_KEY` path above); `SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` for real sign-in (without them the hosted app offers the demo sandbox only).

### 🛟 Streamlit Community Cloud (offline fallback)

New app → `apps/demo-streamlit/streamlit_app.py`. It installs from `requirements.txt` (exported from `uv.lock` with the `demo` extra). Or use Docker: `make compose-up`.

---

<div align="center"><sub>🇧🇩 Built for Bangladesh's export factories · every tonne traced</sub></div>
