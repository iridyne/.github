# Iridyne

An independent applied-AI lab in Shanghai, maintained by [@iridite](https://github.com/iridite) (Yixian HU). We study how coding agents behave in real sessions and ship the checks as small open-source tools.

## Research

### [akribeia](https://github.com/iridyne/akribeia)

An empirical study of `1,104` recorded coding and research sessions (`131,687` tool calls, `24.58B` prompt tokens), with a public falsification register and a minimal reference prototype.

- In a blind 20-session calibration (κ = 0.30), `60%` of non-lexical `Esc` interrupts were people adding context mid-stream, not correcting an error.
- Mounting 171 MCP tools globally made the first request `61.8%` larger. Pruning scaffolding and switching to line-verified edits cut `edit` failures from `7.21%` to `0.81%`.
- Naive before/after comparisons on one developer's work gave false positives `41.6%` of the time; a paired permutation test brought that to `5.6%`.

### [hodos](https://github.com/iridyne/hodos)

An evidence-gated discovery loop for multimodal research: checks against validation erosion and a single-reveal confirmation step.

## Tools

### [replica](https://github.com/iridyne/replica)

Checks outbound writing against your own voice and a deterministic AI-slop rule set. Python standard library only; runs as a CLI, a Claude Code plugin, or an Agent Skill.

- Benchmark v0.2.0: `0/24` structural false positives on human texts (9 from public repositories committed before 2022), `25/25` known slop samples caught, `6/6` edit pairs kept their facts.

### Smaller utilities

- [flomo-mcp](https://github.com/iridyne/flomo-mcp): local stdio MCP server for flomo notes, 22 tools, offline fallback (TypeScript).
- [cinnabar](https://github.com/iridyne/cinnabar): offline streaming speech input for Linux (Rust, Sherpa-ONNX / Paraformer).
- [traindeck](https://github.com/iridyne/traindeck): terminal dashboard for long ML training runs (Python, Rich).

Contact: iridite@foxmail.com · [iridite.github.io](https://iridite.github.io)
