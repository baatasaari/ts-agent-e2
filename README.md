# LBG Targeted Support Agent Platform

**Version 2.0.0 · FCA PS25/22 live 6 April 2026 · GCP + ADK + Neo4j**

An enterprise-grade agentic AI platform that identifies the most appropriate
targeted support suggestion for an LBG consumer through a five-zone pipeline:
intent classification → trait graph construction → conversational gap-fill →
deterministic segment matching → PS25/22 compliance validation → audited delivery.

> **PS25/22 Note:** Mortgages, pure protection insurance, and debt/credit products
> are **explicitly out of scope** per PS25/22 Ch.3 / DC-001. This platform covers
> Retail Investments, Structured Deposits, DC Pension Accumulation, and
> DC Pension Decumulation only.

---

## Table of Contents

1. [Project Structure](#project-structure)
2. [Architecture Overview](#architecture-overview)
3. [Prerequisites](#prerequisites)
4. [Installation](#installation)
5. [Running the Interactive Demo](#running-the-interactive-demo)
6. [Running the Tests](#running-the-tests)
7. [Generating Test Data](#generating-test-data)
8. [Running the Regulatory Visualiser](#running-the-regulatory-visualiser)
9. [Zone-by-Zone Flow](#zone-by-zone-flow)
10. [PS25/22 Ontology Catalogue](#ps2522-ontology-catalogue)
11. [Compliance Check Framework](#compliance-check-framework)
12. [FCA Compliance Invariants](#fca-compliance-invariants)
13. [EAMGP Signal Taxonomy](#eamgp-signal-taxonomy)
14. [Known Limitations](#known-limitations)
15. [Production Deployment Notes](#production-deployment-notes)

---

## Project Structure

```
ts_agent/                                   ← project root
│
├── pyproject.toml                          ← build, pytest settings, coverage config
├── conftest.py                             ← pytest sys.path bootstrap
├── requirements-core.txt                   ← pinned core deps (demo + tests)
├── requirements-adk.txt                    ← google-adk (production LLM only)
├── run_demo.py                             ← interactive CLI demo (no LLM required)
├── generate_test_data.py                   ← generates 3 v2 CSV test datasets
│
├── ts_agent/                               ← source package
│   │
│   ├── config/
│   │   └── segments.py                    ← PS25/22 ontology: 14 situations,
│   │                                         14 segments, 14 suggestions, 43 checks
│   │
│   ├── domain/
│   │   └── models.py                      ← all domain types: TraitNode, TraitGraph,
│   │                                         SegmentHypothesis, ExplainabilityBundle,
│   │                                         CheckSeverity, CheckPhase, ComplianceCheckResult
│   │
│   ├── ml/
│   │   └── predictor.py                   ← sklearn pipeline, SegmentPredictor,
│   │                                         IterativeSegmentPredictor, SHAP, IG matrix
│   │                                         16 v2 feature columns (investment + pension)
│   │
│   ├── observability/
│   │   ├── signals.py                     ← EAMGP emit(), timed(), listener API
│   │   ├── session_store.py               ← SessionStore, SessionRecord, SessionIndex
│   │   └── session_builder.py             ← replays scenarios → SessionStore (visualiser)
│   │
│   ├── resilience/
│   │   └── graph_writer.py                ← ResilientNeo4jWriter: circuit breaker, DLQ
│   │
│   ├── explainability/
│   │   └── explainer.py                   ← ConsumerExplainer, PS25/22 mandatory
│   │                                         disclosures (DEL-001–DEL-008, DEL-014)
│   │
│   ├── zones/
│   │   ├── zone1_graph_builder.py         ← Zone 1: bank data → TraitGraph
│   │   ├── session_resume.py              ← Zone 2: disconnection recovery (INV-09)
│   │   ├── zone2/
│   │   │   ├── tools.py                   ← Zone 2: 4 ADK FunctionTools for gap-fill
│   │   │   │                                 + excluding characteristic enforcement (PDC-001)
│   │   │   └── agent.py                   ← Zone 2: ADK LlmAgent (Gemini 2.0 Flash)
│   │   ├── zone3/
│   │   │   ├── suggestion_engine.py       ← Zone 3: PS25/22 compliance check evaluation
│   │   │   │                                 (PDC + DEL phase checks, 8 core rules)
│   │   │   └── delivery_agent.py          ← Zone 4: DeliveryCoordinator, INV-05 gate
│   │   └── agent/
│   │       └── lead_agent.py              ← LeadOrchestrator: wires all zones
│   │
│   └── visualiser/                        ← regulatory audit visualiser
│       ├── app.py                         ← Dash app (localhost:8050)
│       ├── data_adapter.py                ← enriches signals; 40 v2 char_ids mapped
│       ├── static_report.py               ← standalone HTML report per session
│       └── components/                    ← six Plotly panel builders
│
└── tests/
    ├── fixtures/factories.py              ← all domain object factories
    ├── datasets/scenario_catalogue.py     ← 22 v2 canonical scenarios
    │                                         (14 EMIT · 2 REVIEW · 6 SUPPRESS)
    ├── evaluation/
    │   └── test_pipeline_evaluation.py    ← 113 E2E assertions (all 22 scenarios)
    ├── integration/
    │   └── test_end_to_end_csv.py         ← 79 integration tests driven by CSVs
    └── unit/                              ← 493 unit tests across 11 files
```

**Test totals:** 685 passed · 5 skipped · 1 xfailed · 0 failed · 36s

---

## Architecture Overview

```
Mobile / Web Client
        │  JWT · rate-limit · routing
        ▼
    Apigee Gateway
        │
        ▼
Lead Orchestrator  (GCP Agent Engine)
        │
        ├─ Zone 0  ─ DeBERTa Intent Classifier ──────────── ClassifiedIntent
        │              14 intents → 14 situations (PS25/22 COBS 9B.3)
        │
        ├─ Zone 1  ─ TraitGraphBuilder ─── bank data ─────── TraitGraph → Neo4j
        │              40 v2 char_ids across 6 branches
        │
        ├─ Zone 1.5 ─ IterativeSegmentPredictor  (sklearn)
        │              16-feature v2 vector · SHAP attribution · IG fill order
        │
        ├─ Zone 2  ─ GapFillAgent  (ADK LlmAgent · Gemini 2.0 Flash)
        │              ├── get_next_question   (IG-ordered gap fill)
        │              ├── record_consumer_answer
        │              ├── check_graph_completeness
        │              └── match_segment ──── excluding char enforcement ── segment_id
        │                                      (PDC-001 · PS25/22 para 3.49)
        │
        ├─ Zone 3  ─ SuggestionEngine ─── 8 core rules + PDC/DEL checks ── gate_disposition
        │              EMIT · HUMAN_REVIEW · SUPPRESS
        │
        └─ Zone 4  ─ DeliveryCoordinator
                       ├── Jinja2 template: TARGETED SUPPORT label (DEL-001)
                       │   nature-and-limitations (DEL-002) · MoneyHelper (DEL-006)
                       │   capital-at-risk (DEL-005) · no-consolidation (DEL-014)
                       ├── ExplainabilityBundle → Cloud Spanner (INV-05)
                       └── consumer_message released after write confirmed

Knowledge Layer:  Neo4j Causal Cluster  (europe-west2)
Observability:    EAMGP → structlog + OpenTelemetry → Cloud Operations
Visualiser:       Dash + Plotly  (localhost:8050  or  standalone HTML)
```

---

## Prerequisites

| Requirement | Minimum | Check |
|-------------|---------|-------|
| Python | 3.12 | `python3 --version` |
| uv | any | `uv --version` |

---

## Installation

### macOS / Linux

```bash
# Install uv (skip if installed)
curl -LsSf https://astral.sh/uv/install.sh | sh && source ~/.zshrc

# Clone / enter project
cd ts_agent

# Create environment and install
uv venv --python 3.12
source .venv/bin/activate
uv pip install -r requirements-core.txt
uv pip install plotly==6.7.0 dash==4.1.0 dash-bootstrap-components==2.0.4
uv pip install -e . --no-build-isolation

# Verify
python -c "from ts_agent.config.segments import SEGMENTS; print(len(SEGMENTS), 'segments')"
# → 14 segments
```

### Windows

```batch
uv python install 3.12
cd ts_agent
uv venv --python 3.12
.venv\Scripts\activate.bat
uv pip install -r requirements-core.txt
uv pip install plotly==6.7.0 dash==4.1.0 dash-bootstrap-components==2.0.4
uv pip install -e . --no-build-isolation
```

### Production ADK (GCP access required)

```bash
uv pip install -r requirements-adk.txt
gcloud auth application-default login
export GOOGLE_CLOUD_PROJECT=your-gcp-project-id
```

---

## Running the Interactive Demo

No LLM, no Neo4j, no cloud account required.

```bash
python run_demo.py
```

Select a scenario from the menu (1–8). The demo walks through Zone 1 → Zone 2
gap-fill (you answer questions in the terminal) → Zone 3 rule evaluation →
Zone 4 delivery with all PS25/22 mandatory disclosures.

**Trigger specific outcomes:**

| Outcome | How |
|---------|-----|
| HUMAN_REVIEW | Answer `yes` to the vulnerability question on any scenario |
| SUPPRESS (low confidence) | Enter very minimal answers (only 1–2 traits) |
| SUPPRESS (existing product) | Scenario 1: answer `yes` to "already hold S&S ISA?" |
| SUPPRESS (lump sum > £75k) | Scenario 4: enter `80000` as lump sum amount |

---

## Running the Tests

```bash
# Fast run — no coverage
pytest --no-cov -q
# → 685 passed · 5 skipped · 1 xfailed in ~36s

# With coverage (91%)
pytest
# → 685 passed · 5 skipped · 1 xfailed in ~46s

# Specific suites
pytest tests/unit/zones/zone3/     --no-cov -v   # 100 tests · engine + prohibitions
pytest tests/evaluation/            --no-cov -v   # 113 tests · E2E all 22 scenarios
pytest tests/integration/           --no-cov -v   # 79 tests  · CSV-driven (requires data)
pytest tests/unit/observability/    --no-cov -v   # 111 tests · signals + session builder

# Run with JUnit XML (for CI)
pytest --no-cov --junit-xml=test_report.xml
```

**Test result meanings:**

| Result | Count | Meaning |
|--------|-------|---------|
| PASSED | 685 | Assertion passed |
| SKIPPED | 5 | `zone2_suppress` scenarios: exclude from Zone-3-only tests (correct — verified in evaluation suite) |
| XFAILED | 1 | `test_paraphrase_variants_coerce_consistently`: descriptive paraphrases coerce to `str` vs numeric `int` — expected until Zone 0 entity extraction is implemented |

---

## Generating Test Data

```bash
python generate_test_data.py
# ~30 seconds; creates three files in the project root
```

| File | Rows | Purpose |
|------|------|---------|
| `ts_agent_consumer_profiles.csv` | 3,000 | E2E system testing. All 40 v2 char_id columns, all 12 rule outcomes, `gate_disposition` label. 14 segments × ~214 records. |
| `ts_agent_ml_training.csv` | 3,000 | ML training. 16 feature columns = `ALL_FEATURE_COLUMNS`. Pre-split 80/10/10 TRAIN/VAL/TEST. Domain-specific features are NaN for segments in other domains. |
| `ts_agent_sample_prompts.csv` | 44 | Consumer utterances. 14 intent prompts (one per situation) + 25 v2 trait gap-fill prompts + 5 edge cases. Each has 3 paraphrase variants. |

Then run the integration tests:

```bash
pytest tests/integration/ --no-cov -v   # 79 passing + 1 xfailed
```

---

## Running the Regulatory Visualiser

```bash
# Live Dash app
python -c "
from ts_agent.visualiser.app import create_app, build_demo_store
store = build_demo_store()
app   = create_app(store)
print(f'Loaded {store.record_count()} sessions')
app.run(debug=False, port=8050)
"
# Open http://localhost:8050
```

```bash
# Standalone HTML reports (no server needed)
python -c "
from ts_agent.visualiser.app import build_demo_store
from ts_agent.visualiser.static_report import generate_static_report
store = build_demo_store()
for gate in ['EMIT', 'HUMAN_REVIEW', 'SUPPRESS']:
    rec  = next(r for r in store.all_records() if r.gate_disposition == gate)
    path = generate_static_report(rec, f'ts_report_{gate.lower()}.html')
    print('Written:', path)
"
```

The visualiser has six layers: Session Overview (L2) · Conversation Transcript (L1)
· EAMGP Signal Trace (L3) · Compliance Gate Table (L4) · ML Prediction Chain (L5)
· Decision Flow Sankey (L6).

---

## Zone-by-Zone Flow

```
Consumer: "I want to make the most of my ISA allowance before April"
          │
          ▼  Zone 0 — DeBERTa (upstream)
          │  intent_id = "INTENT-ISA-ALLOWANCE"  →  SIT-INV-003
          │
          ▼  Zone 1 — TraitGraphBuilder
          │  Bank data: savings=£2,000 · account_tenure=24mo · no ISA sub this year
          │  tax_year_window=True (within 90 days of 5 April)
          │  Missing: CHAR-B3A-I1 (risk appetite) · CHAR-B3B-I1 (investment experience)
          │  Written to Neo4j (HARD gate — INV-01)
          │
          ▼  Zone 1.5 — IterativeSegmentPredictor
          │  P(SEG-INV-003 | known) = 0.79 · fill_order = [B3A, B3B]
          │
          ▼  Zone 2 — GapFillAgent  (Gemini 2.0 Flash)
          │  Turn 1: "On a scale of 1–5, how comfortable are you with investment risk?"
          │  Consumer: "About a 3"  →  CHAR-B3A-I1 = 3.0
          │  Turn 2: "Have you invested before?"
          │  Consumer: "No"  →  CHAR-B3B-I1 = 0
          │  match_segment: SEG-INV-003 ✓ (all including criteria met, no excluding chars)
          │
          ▼  Zone 3 — SuggestionEngine
          │  Candidate: SUG-INV-003 (STOCKS_SHARES_ISA_TAX_YEAR)
          │  R-001: segment match ✓ · R-002: age >= 18 ✓ · R-003: not vulnerable ✓
          │  R-004: no ISA sub this year ✓ · R-005: no risk floor for TAX_YEAR ✓
          │  R-006: no experience required for entry-level TAX_YEAR prompt ✓
          │  R-007: surplus positive ✓ · R-009: confidence 0.79 ≥ 0.75 ✓
          │  Gate: EMIT
          │
          ▼  Zone 4 — DeliveryCoordinator
          │  INV-05: ExplainabilityBundle → Spanner (write confirmed)
          │  Template renders:
          │    ⚠ TARGETED SUPPORT — This is targeted support, not personalised advice.
          │    "Use Your ISA Allowance Before Tax Year End"
          │    Characteristics: savings ≥ £500 · no ISA sub this year · within 90 days
          │    Not a comprehensive individual assessment.
          │    MoneyHelper: moneyhelper.org.uk
          │    Reference: <audit_id> | FCA firm: FRN-119278
          │
          Consumer sees the message.
```

---

## PS25/22 Ontology Catalogue

All defined in `ts_agent/config/segments.py`. **14 situations · 14 segments · 14 suggestions.**

### Domains

| Domain | Situations | Segments |
|--------|-----------|---------|
| Retail Investments | SIT-INV-001–006 | SEG-INV-001–006 |
| Structured Deposits | SIT-SD-001 | SEG-SD-001 |
| DC Pension Accumulation | SIT-PEN-001–003 | SEG-PEN-001–003 |
| DC Pension Decumulation | SIT-DEC-001–004 | SEG-DEC-001–004 |

### Situations (14)

| ID | Label | Trigger |
|----|-------|---------|
| SIT-INV-001 | Cash Drag — Under-invested Saver | Firm initiative |
| SIT-INV-002 | First-Time Investor — Knowledge Barrier | Consumer request |
| SIT-INV-003 | ISA Allowance Non-Utilisation — Tax Year End | Firm initiative |
| SIT-INV-004 | Lump Sum Capital Event — Investment Direction | Both |
| SIT-INV-005 | Dormant Investment Account — Re-engagement | Firm initiative |
| SIT-INV-006 | Regular Saver Seeking Investment Upgrade | Firm initiative |
| SIT-SD-001 | Maturing Fixed-Rate Deposit — Reinvestment Direction | Firm initiative |
| SIT-PEN-001 | Under-saving for Retirement — Below Adequacy Benchmark | Firm initiative |
| SIT-PEN-002 | Default Fund Disengagement — Lifecycle Mismatch | Firm initiative |
| SIT-PEN-003 | Life Event — Contribution Review Opportunity | Firm initiative |
| SIT-DEC-001 | Approaching Retirement — No Decumulation Plan (45–65) | Firm initiative |
| SIT-DEC-002 | Small Pot — Imminent Retirement Decision | Both |
| SIT-DEC-003 | Annuity Consideration — Guaranteed Income Exploration | Consumer request |
| SIT-DEC-004 | Drawdown Review — Consumer Already in Drawdown | Firm initiative |

### Segments (14) — Key Criteria

| Segment | Situation | Key Including Characteristics | Key Excluding Characteristics |
|---------|-----------|------------------------------|-------------------------------|
| SEG-INV-001 | SIT-INV-001 | savings £10k–£100k · no investment · tenure ≥ 12mo | Vulnerability · high-cost debt · HNW |
| SEG-INV-002 | SIT-INV-002 | aged 18–40 · employed/SE · savings £500–£25k · no investment | Vulnerability · active high-cost debt |
| SEG-INV-003 | SIT-INV-003 | no ISA sub this year · savings ≥ £500 · within 90 days of 5 April | Vulnerability · ISA limit already reached |
| SEG-INV-004 | SIT-INV-004 | lump sum £5k–£75k · no investment instruction | Vulnerability · lump sum > £75k (exit TS) · arrears |
| SEG-INV-005 | SIT-INV-005 | holds investment · inactive ≥ 12 months | Vulnerability · recently engaged |
| SEG-INV-006 | SIT-INV-006 | regular saving ≥ £50/mo for ≥ 6 months · no investment | Vulnerability · high-cost debt |
| SEG-SD-001 | SIT-SD-001 | deposit maturing ≤ 60 days · no reinvestment instruction | Vulnerability · deposit > £100k |
| SEG-PEN-001 | SIT-PEN-001 | aged 25–57 · contribution ≤ 8% · active DC · projected shortfall | Vulnerability · hardship · within 5 yrs of retirement |
| SEG-PEN-002 | SIT-PEN-002 | 100% default fund · no active selection ever · active DC | Vulnerability · recently engaged |
| SEG-PEN-003 | SIT-PEN-003 | life event signal · contribution ≤ 12% · active DC | Vulnerability · hardship · within 5 yrs of retirement |
| SEG-DEC-001 | SIT-DEC-001 | aged 45–65 · DC pension · no access plan | Vulnerability · already in drawdown · DB transfer |
| SEG-DEC-002 | SIT-DEC-002 | pot £5k–£30k · within 5 yrs of retirement · no access plan | Vulnerability · trivial commutation (<£2k) · above ceiling (>£30k) |
| SEG-DEC-003 | SIT-DEC-003 | expressed annuity interest · DC pension · aged ≥ 50 | Vulnerability · DB safeguarded benefits |
| SEG-DEC-004 | SIT-DEC-004 | in active drawdown · no review ≥ 18 months · cash drag flag | Vulnerability · recent independent advice |

### Suggestions (14) — Absolute Prohibitions

All suggestions carry `DC-002` (no pension consolidation) and `DC-003` (no specific annuity product). Pension domain suggestions additionally carry `DEL-014` (no-consolidation affirmative statement) and `DEL-006` (Pension Wise mandatory signpost, COBS 19).

---

## Compliance Check Framework

43 checks across 5 phases (fca_ts_compliance_checks.yml).

| Phase | IDs | Count | When Evaluated |
|-------|-----|-------|---------------|
| Pre-launch | PL-001–002 | 2 | Firm-level (not per session) |
| Design | DC-001–011 | 11 | Segment/suggestion design time |
| Pre-delivery | PDC-001–007 | 7 | Per consumer session (Zone 3) |
| Delivery | DEL-001–014 | 14 | Per delivery (Zone 4) |
| Monitoring | MON-001–009 | 9 | Ongoing (not per session) |

**Gate disposition mapping:**

| Severity | Gate outcome |
|----------|-------------|
| `HARD_BLOCK` | SUPPRESS (absolute halt) |
| `BOUNDARY_CHECK` | SUPPRESS (exit TS) |
| `SOFT_WARNING` | HUMAN_REVIEW |
| `DISCLOSURE_REQUIRED` (missing) | HUMAN_REVIEW |
| `INFORMATION_REQUIRED` (missing) | HUMAN_REVIEW |
| `LOGGING_REQUIRED` | EMIT (audit only) |

**Per-session evaluated checks (Phase 2 + 3):**

| ID | Severity | Description |
|----|----------|-------------|
| PDC-001 | HARD_BLOCK | Segment alignment verified (all including criteria met, no excluding) |
| PDC-002 | HARD_BLOCK | Data accuracy verification (stale data must be confirmed) |
| PDC-003 | HARD_BLOCK | No known unsuitability (vulnerability + hardship + arrears) |
| PDC-004 | HARD_BLOCK | Retail client classification confirmed |
| PDC-005 | HARD_BLOCK | Not a Pension Dashboard post-view service |
| PDC-006 | HARD_BLOCK | Directly authorised firm only (no appointed representatives) |
| PDC-007 | INFO_REQUIRED | Medium-materiality assumption consumer check completed (ML confidence ≥ 0.75) |
| DEL-001 | HARD_BLOCK | Mandatory 'targeted support' service label |
| DEL-002 | HARD_BLOCK | Not personalised advice — nature and limitations disclosure |
| DEL-003 | HARD_BLOCK | Segment characteristics disclosed to consumer |
| DEL-005 | DISCLOSURE | Capital at risk disclosure (investment products) |
| DEL-006 | HARD_BLOCK | MoneyHelper mandatory signpost (+ Pension Wise for pension domains) |
| DEL-012 | HARD_BLOCK | COBS 4 — fair, clear, not misleading |
| DEL-013 | LOGGING | Delivery audit record mandatory |
| DEL-014 | INFO_REQUIRED | No pension consolidation affirmative statement |

---

## FCA Compliance Invariants

| ID | Zone | Statement |
|----|------|-----------|
| INV-01 | Zone 1→2 | TraitGraph confirmed in Neo4j before Zone 2 starts |
| INV-02 | Zone 1.5 | ML prediction influences fill order only — never final segment |
| INV-03 | Zone 1.5 | Every SegmentHypothesis persisted (Neo4j or DLQ) before next turn |
| INV-04 | Zone 3 | No suggestion delivered unless all HARD_BLOCK checks pass |
| INV-05 | Zone 4 | Cloud Spanner write confirmed before consumer message released |
| INV-06 | Zone 4 | Consumer message from Jinja2 template only — no LLM-generated text |
| INV-07 | Zone 3 | `SUGGESTION_RULE_EVALUATED` signal emitted for every check |
| INV-08 | Ontology | No ontology node modified without GitOps PR + SMCR sign-off |
| INV-09 | Session | Consumer never re-asked about a trait already KNOWN in TraitGraph |
| INV-10 | Zone 4 | `ExplainabilityBundle.symbolic_trace` complete before Spanner write |

---

## EAMGP Signal Taxonomy

| Zone | Signal | Level |
|------|--------|-------|
| Zone 1 | `GRAPH_BUILD_START` / `GRAPH_BUILD_COMPLETE` | INFO |
| Zone 1 | `NEO4J_WRITE_HARD_FAIL` / `NEO4J_CIRCUIT_OPENED` | ERROR |
| Zone 1.5 | `SEG_PREDICT_START` / `SEG_PREDICT_COMPLETE` | INFO |
| Zone 1.5 | `SEG_PREDICT_DRIFT` / `SEG_GAP_REORDERED` | WARN |
| Zone 2 | `GAP_FILL_QUESTION_ASKED` / `GAP_FILL_ANSWERED` | INFO |
| Zone 2 | `SEGMENT_MATCHED` / `SEGMENT_NO_MATCH` / `SEGMENT_EXCLUDED` | INFO/WARN |
| Zone 3 | `SUGGESTION_CANDIDATES_RETRIEVED` | INFO |
| Zone 3 | `SUGGESTION_RULE_EVALUATED` (INV-07) | INFO |
| Zone 3 | `SUGGESTION_REJECTED` / `SUGGESTION_SUPPRESSED` | INFO/WARN |
| Zone 3 | `SUGGESTION_GATE_HUMAN_REVIEW` / `SUGGESTION_VALIDATED` | WARN/INFO |
| Zone 4 | `OUTPUT_CONSTRUCTED` / `AUDIT_WRITE_CONFIRMED` | INFO |
| Zone 4 | `CONSUMER_EXPLAIN_SERVED` | INFO |

---

## Known Limitations

| ID | Description | Fix |
|----|-------------|-----|
| ML-GAP-01 | `pension_contribution_pct`, `pension_pot_value` etc. are NaN for investment segments and investment features are NaN for pension segments. ML accuracy is ~39% on 14-class (>5× random baseline). Features are domain-specific by design. | Add a domain-routing layer before the segment predictor — one predictor per domain (4 classes each) would give ~70%+ per-domain accuracy. |
| ADK-01 | `zone2/agent.py` and `lead_agent.py` are 0% covered — require live Gemini LLM + GCP Vertex AI. | Needs GCP integration test environment. All 4 tool functions are 95% covered via FakeToolContext. |
| PROMPT-01 | Descriptive paraphrase variants ("I'm in my mid-thirties") coerce to `str` while numeric utterances coerce to `int`. Type consistency xfail expected. | Zone 0 DeBERTa entity extraction would normalise slot values before coercion. |
| VIS-01 | Visualiser has no authentication. | Add IAP (Identity-Aware Proxy) before exposing externally. |

---

## Production Deployment Notes

| Component | Production | Local equivalent |
|-----------|-----------|-----------------|
| Intent classifier (Zone 0) | DeBERTa-v3 on Vertex AI Prediction | Hardcoded intent from demo menu |
| TraitGraph persistence | Neo4j Causal Cluster (europe-west2) | Python dict in memory |
| ADK runner | GCP Agent Engine | FakeToolContext in tests |
| LLM | Gemini 2.0 Flash (Vertex AI) | Your keyboard |
| Audit log | Cloud Spanner | `audit_confirmed=False` (held) |
| Signal routing | Cloud Operations / BigQuery | In-memory SessionStore |

### Environment variables (production)

```bash
NEO4J_URI=bolt://neo4j-leader.europe-west2.internal:7687
NEO4J_USER=ts_agent
NEO4J_PASSWORD=<from Secret Manager>
GOOGLE_CLOUD_PROJECT=lbg-ts-platform-prod
SPANNER_INSTANCE=ts-audit
SPANNER_DATABASE=ts_events
PUBSUB_DLQ_TOPIC=projects/lbg-ts-platform-prod/topics/ts-dlq
GEMINI_MODEL=gemini-2.0-flash
```
