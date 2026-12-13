# Iridyne

Independent research and open-source workspace maintained by [**@iridite**](https://github.com/iridite), focused on longitudinal human–agent collaboration, tacit preference & voice modeling, and statistical evaluation for coding agents.

## Active Research & Prototypes

### [akribeia](https://github.com/iridyne/akribeia)

An empirical trace study, public falsification ledger (`51` claims, `8` refuted industry assumptions `F-001`–`F-008`), and minimal zero-dependency Python 3.12+ reference prototype grounded in `1,104` real coding and research sessions (`131,687` tool calls, `24.58B` input tokens).

- **Empirical departure from one-shot benchmarks:** Blind `20`-session human calibration ($\kappa = 0.30$) showed `60%` of mid-stream `Esc` interrupts append new context rather than repair errors; wire-payload forensics showed global MCP mounts add `+61.8%` Turn-1 overhead while subtractive pruning + line-verified `ACI` edits cut daily file-edit failures from `7.21%` to `0.81%` (`-57.1%` tokens/completed session).
- **Four falsifiable architectural proposals (`Proposals I–IV`):** Comprehension-preserving autonomy contracts (pre-flight boundary freeze + one-page verdict / anchored evidence split), typed streaming-intent channels (*in-flight append* vs. *corrective halt*), paired prompt-vs-schema leverage crossover tests, and mandatory `20`-session trial-and-retirement windows guarded by randomized alternating paired permutation tests (`41.6% → 5.6%` false-positive control).

### [replica](https://github.com/iridyne/replica)

Agent-native personal voice modeling and post-write verification toolkit (`Python 3.12+` standard library + native Claude Code `PostToolUse` hook).

- **Tacit voice extraction across three layers:** Models punctuation/sentence rhythm (`L1`), clause/discourse structure (`L2/L3`), and personal word-frequency log-odds (`L5`) across medium-weighted user corpora (past emails, notes, and downweighted voice transcripts), while learning tacit preferences from minimal human edit diffs.
- **Uncontaminated evaluation & Next-Gen normative track (`v0.5` roadmap):** Verified in CI against a `20%` personal holdout and `55` pre-2022 human open-source engineering docs (`0/24` false alarms on human prose); currently expanding from personal voice fidelity (*Is-It-Me*) into contrastive normative quality induction (*Is-It-Good*).

## Companion Utilities

- [cinnabar](https://github.com/iridyne/cinnabar) — Offline streaming speech input tool for Linux (`Rust`, Sherpa-ONNX / Paraformer).
- [traindeck](https://github.com/iridyne/traindeck) — Terminal dashboard for monitoring long-running ML training runs (`Python`, Rich).
