## Iridyne

**Evidence-Gated AI Systems · Harness Verification · Reproducible Research Engineering**

Iridyne builds local-first AI execution runtimes, deterministic harness verification tooling, and reproducible clinical/quantitative research pipelines.

---

### Active Projects

| Repository | Scope | Key Engineering Primitives |
|---|---|---|
| [**`akribeia`**](https://github.com/iridyne/akribeia) | Coding-Agent Harness Verification | Zero-dependency Python stdlib wire-payload contract gate (`INC-0006` anti-vacuous witness pairing + MCP tool-schema budget gate), privacy-safe JSONL trace telemetry (`995` sessions / `19.2B` tokens), and N-of-1 AR(1) permutation power simulator. |
| [**`aletheia`**](https://github.com/iridyne/aletheia) | Local-First Agentic Runtime | Deterministic execution boundaries, gateway lifecycle management, and auditable state transitions. |
| [**`medfusion`**](https://github.com/iridyne/medfusion) | Clinical Multimodal Modeling | Reproducible tabular + imaging workflows with statistical validation (`DeLong` AUC tests, ROC/calibration). |
| [**`traindeck`**](https://github.com/iridyne/traindeck) | ML Experiment Telemetry | Rich terminal dashboard for monitoring long-running training runs. |
| [**`cinnabar`**](https://github.com/iridyne/cinnabar) | Linux Offline ASR | Rust real-time streaming speech input powered by Sherpa-ONNX & Paraformer. |

---

### Engineering Principles

1. **Deterministic Gates Before Probabilistic Judges:** Wire-level payload checks, schema contracts, and fail-closed startup gates precede model-graded scoring.
2. **Statistical Discipline Under Serial Dependence:** Longitudinal single-user evaluations guard against AR(1) autocorrelation inflation and retain refuted hypotheses in version-controlled ledgers.
3. **Minimal Dependencies:** Verification tools and core gates stay fast, auditable, and runnable with zero external runtime bloat.

> **"Precision in Data. Logic in Execution."**
