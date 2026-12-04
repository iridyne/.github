# Iridyne

Independent engineering workspace focused on post-ChatGPT human-agent systems and local-first AI software.

Code generation is no longer the main bottleneck. The work here focuses on meta-level human-agent collaboration, deterministic execution boundaries around stochastic models, and statistical verification that separates real workflow gains from autocorrelated noise.

## Flagship Systems

### [akribeia](https://github.com/iridyne/akribeia)

A research prototype studying meta-level human-agent interaction. Akribeia implements a mixed-initiative co-evolution loop where the human owns goals, constraints, and merge decisions, while the agent inspects raw execution traces to propose workflow updates.

To keep those experiments grounded in real runtime behavior, the repository ships a zero-dependency Python 3.12 verification stack:

- Read-only trace adapters for OMP, Claude Code, and Codex logs, backing a published `1,077`-session cross-runtime empirical study.
- Cross-provider wire-payload gates (Anthropic and OpenAI) covering rule delivery, `requires_witness` anti-vacuous checks (`INC-0006`), Prompt Cache SHA-256 prefix drift, and MCP tool-schema context budgets.
- N-of-1 randomized alternating experimental designs and permutation tests that reduce AR(1) serial-dependence false positives from `41.6%` to `5.6%` in simulation, paired with a versioned falsification register (`F-001` to `F-006`).

### [aletheia](https://github.com/iridyne/aletheia)

A local-first AI-native trading research system (current declared scope: crypto spot and perpetuals on Bitget Demo; live trading is out of scope).

Aletheia separates model judgment from financial state changes. The model proposes directional hypotheses, while deterministic code compiles immutable entry plans, runs risk checks, and routes exchange mutations through a single Execution Gateway. Accounting reconciles strictly on verified exchange fills, restarts pause AI execution until open state is audited, and offline evaluation tracks counterfactual outcomes with rollback-gated learning.

## Active Private Research

`replica` (private) studies evidence-first personal voice distillation, bilingual stylometric profiling, and deterministic structural anti-slop gating for human-agent writing workflows.

## Other Public Tools

- [cinnabar](https://github.com/iridyne/cinnabar) is an offline streaming speech input tool for Linux written in Rust on top of Sherpa-ONNX and Paraformer.
- [traindeck](https://github.com/iridyne/traindeck) is a terminal dashboard built with Python and Rich for monitoring long-running ML training runs.

## Working Rules

Deterministic checks run before model-graded scores. Payload contracts, explicit runtime boundaries, and fail-closed startup checks have to pass before any LLM judge enters the loop.

Every workflow or scaffold edit is treated as an experiment with a falsifier. Single-developer coding sessions are autocorrelated time series, so naive before/after averages mislead; refuted hypotheses stay in the repository ledger instead of getting deleted.

Verification tools stay small and runnable with zero external dependencies. A gate that requires a heavy environment setup just to inspect a request payload or a local JSONL log rarely gets run in practice.
