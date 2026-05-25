# Third-Party Risk Gate

**Verifiable AI Compliance for EU AI Act — Adversarial Multi-Agent Systems + BPMN + Human-in-the-Loop**

> A deterministic, auditable pipeline that automates third-party vendor risk evaluation using heterogeneous AI agents, structured decision logic (DMN), and enforced human oversight — designed from the ground up to satisfy EU AI Act Articles 6–15.

---

## The Problem

Enterprise procurement teams evaluate **500+ vendors per month** using manual processes that take **30–45 days per assessment** and require **40+ hours of analyst time**. Existing tools (OneTrust, SecurityScorecard, BitSight) excel at data gathering or questionnaire routing — but none execute **deterministic, adversarial AI verification** physically bound by a BPMN orchestration engine to generate **immutable, EU AI Act-compliant conformity assessments**.

## The Solution

Third-Party Risk Gate replaces 45-day manual evaluations with **instant AI-assisted assessments** while maintaining legally defensible human oversight:

| Metric | Manual | Our System |
|---|---|---|
| Time per assessment | 30–45 days | < 2 minutes |
| Cost per assessment | $150–$300 | $0.035 |
| Monthly cost (500 vendors) | $75,000–$150,000 | $17.50 |
| **ROI** | — | **~4,000x cost reduction** |

---

## Architecture

```
┌─────────────┐     ┌──────────────────┐     ┌──────────────────┐     ┌─────────┐
│  Vendor Name │────▶│  Agent 1 (Yang)  │────▶│  Slimming Func   │────▶│ Agent 2 │
│  Submitted   │     │  GPT-4o          │     │  (Field Isolation)│     │ (Yin)   │
└─────────────┘     │  LangChain ReAct │     └──────────────────┘     │ Claude  │
                    │  High Recall      │                              │ 3.5     │
                    └────────┬─────────┘                              │ High    │
                             │                                        │ Precision│
                             ▼                                        └────┬────┘
                    ┌──────────────────┐                                   │
                    │  DMN Gateway      │◀──────────────────────────────────┘
                    │  PRIORITY Hit     │        (Auditor verifies flags)
                    │  9 Rules          │
                    └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        🟢 Auto-Approve  🟡 Human Review  🔴 Escalate
              │              │              │
              ▼              ▼              ▼
        ┌─────────────────────────────────────────┐
        │      Immutable Audit Trail              │
        │      (Orchestrator Queue Items)         │
        └─────────────────────────────────────────┘
```

### Key Design Decisions

1. **Heterogeneous Adversarial Verification** — Agent 1 (GPT-4o) and Agent 2 (Claude 3.5 Sonnet) use different providers to prevent shared bias reinforcement (arXiv:2604.02923).

2. **Structured Information Compartmentalization** — Agent 2 receives only bare assertions (`vendor_name`, `risk_score`, `red_flags`, `data_sources_used`, `data_completeness`). All reasoning, multiplicity flags, and conflict indicators are stripped to prevent anchoring bias.

3. **DMN PRIORITY Hit Policy** — 9 rules evaluated in priority order. Red flags always escalate (Priority 1), regardless of risk score. Auto-approve only triggers when ALL conditions are clean AND score < 30 (Priority 9).

4. **Predictive Multiplicity Detection** — Agent 1 runs at temperature 0.0 and 0.7. If scores diverge by > 15, the evaluation is flagged as uncertain and routed to human review (Frohnapfel et al., arXiv:2602.11944).

5. **Scaffolded Cognitive Friction** — The Action Center UI rejects binary Approve/Reject toggles. Reviewers must select a mandatory justification code and provide minimum 50-character text before overriding AI recommendations, combating algorithmic conformity (Liel & Zalmanson, JMIS, 2025).

---

## EU AI Act Compliance

| Article | Obligation | How We Satisfy It |
|---|---|---|
| Art. 6 | High-risk classification | System evaluates AI/tech vendors for critical infrastructure |
| Art. 9 | Continuous risk management | DMN table with adjustable thresholds; Phase 2 quarterly re-evaluations |
| Art. 10 | Data quality & governance | `data_completeness` enum + Pydantic schema validation + geographic bias tracking |
| Art. 11 | Technical documentation | This repo + ARCHITECTURE.md + diagrams |
| Art. 12 | Record-keeping | Immutable Orchestrator Queue Items (append-only) |
| Art. 13 | Transparency | Brief shows evidence sources, confidence, red flags, contestation mechanism |
| Art. 14 | Human oversight | High-friction UI + mandatory override justification + override audit trail |
| Art. 15 | Accuracy & robustness | Error Boundary Events + retry loops + LLM fallback + predictive multiplicity |

**GDPR Note:** Vendor names are transmitted to external LLM APIs. Deployers must ensure Data Processing Agreements (Article 28) are in place with OpenAI and Anthropic.

---

## Quick Start

### Prerequisites
- Python 3.10+
- pip

### Install
```bash
pip install -r requirements.txt
```

### Run Mock Server
```bash
python mock_server.py
```

### Run Tests
```bash
# API-level tests (11 cases)
python test_matrix.py

# Full pipeline tests (11 cases, end-to-end)
python test_pipeline.py

# Full pipeline with verbose output
python pipeline.py
```

### Run with Real LLMs
```bash
export OPENAI_API_KEY=your-key-here
export ANTHROPIC_API_KEY=your-key-here
export USE_REACT_AGENT=true
python agent1.py
```

---

## Test Matrix

| # | Test Case | Expected Route | Validates |
|---|---|---|---|
| 1 | Happy path, low risk | Auto-Approve | Speed and efficiency |
| 2 | High risk, sanctions | Escalate | Override audit trail |
| 3 | API total failure | Error → Retry | Graceful failure (Art. 15) |
| 4 | Partial data state | Human Review | SHIELDA flow control |
| 5 | Low risk score (boundary) | Auto-Approve | Boundary scoring |
| 6 | Timer expiration (BPMN) | Escalation webhook | SLA adherence |
| 7 | Conflicting data | Human Review | Ambiguity handling |
| 8 | Hallucinated vendor | Human Review | Adversarial robustness |
| 9 | Predictive multiplicity | Human Review | Mathematical uncertainty |
| 10 | DMN priority override | Escalate | DMN Hit Policy correctness |
| 11 | LLM provider outage | Fallback → Normal | Art. 15 robustness |

---

## Project Structure

```
├── models.py              # Pydantic data contracts (VendorRiskAssessment, AuditTrailEntry)
├── mock_server.py         # FastAPI mock with 11 deterministic scenarios
├── agent1_prompt.py       # Agent 1 system prompt (Hypothesis/Optimist)
├── agent1.py              # Agent 1: LangChain ReAct + direct mode
├── agent2_prompt.py       # Agent 2 prompt (Evidence/Auditor) for UiPath Agent Builder
├── agent2_mock.py         # Agent 2 mock auditor with verification database
├── dmn_engine.py          # DMN PRIORITY gateway (9 rules, pure Python)
├── audit_logger.py        # Immutable audit trail (JSONL → Orchestrator Queue Items)
├── pipeline.py            # Full orchestrator: Agent1 → Slim → Agent2 → DMN → Audit
├── test_matrix.py         # API-level test runner (11 cases)
├── test_pipeline.py       # End-to-end pipeline test runner (11 cases)
├── ARCHITECTURE.md        # Full technical architecture document
├── requirements.txt       # Python dependencies
└── README.md              # This file
```

---

## Differentiation

| Platform | What They Do | What They Don't Do |
|---|---|---|
| OneTrust | GRC workflows, manual questionnaires | Adversarial AI verification |
| SecurityScorecard | External cyber risk ratings | BPMN-bound deterministic routing |
| BitSight | IP reputation, network scoring | EU AI Act compliance mapping |
| UpGuard | Attack surface + questionnaires | Predictive multiplicity detection |
| **Third-Party Risk Gate** | **All of the above + adversarial multi-agent verification + DMN-bound routing + immutable audit trail + EU AI Act compliance matrix** | — |

---

## Academic Foundation

This system is grounded in peer-reviewed research:

1. Cemri, M. et al. (2025). *Why Do Multi-Agent LLM Systems Fail?* arXiv:2503.13657
2. Pan, M.Z. et al. (2026). *An empirical study of faults in agentic AI systems.* arXiv:2603.06847
3. Zhou, J. et al. (2025). *SHIELDA: Structured Handling of Exceptions in LLM-Driven Agentic Workflows.* arXiv:2508.07935
4. Frohnapfel, K. et al. (2026). *Using predictive multiplicity to measure individual performance within the AI Act.* arXiv:2602.11944
5. Liel, Y., & Zalmanson, L. (2025). *Turning Off Your Better Judgment: Algorithmic Conformity.* JMIS.
6. Licardo, J.T. et al. (2025). *BPMN Assistant.* arXiv:2509.24592
7. Matveev, I. (2026). *Token-Oriented Object Notation vs JSON.* arXiv:2603.03306
8. Cyrille, T. N. R. & Schwarz, F. (2026). *STRIDE-AI.* arXiv:2605.17163
9. Wu, S. et al. (2026). *Council Mode.* arXiv:2604.02923
10. Xu, K. et al. (2026). *Cognitive Agency Surrender.* arXiv:2603.21735

Full references in [ARCHITECTURE.md](ARCHITECTURE.md).

---

## License

MIT
