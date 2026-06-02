# Rui Agent Ops Runbooks

Focused runbooks for local agent runtime recovery, Windows interop, provider health, and configuration drift.

## Focus

This repository keeps operational repair skills together so an agent can diagnose local runtime failures without sorting through authoring, media, or research material.

## Contents

- Registry entries: 12
- Stable skills: 12
- Roadmap entries: 0

## Skills

| Capability | Status | Summary |
| --- | --- | --- |
| [codex-config-drift-recovery](./skills/codex-config-drift-recovery/SKILL.md) | stable | Recover local Codex configuration drift without damaging provider, MCP, memory, or sandbox blocks. |
| [codex-desktop-runtime-maintenance](./skills/codex-desktop-runtime-maintenance/SKILL.md) | stable | Maintain desktop runtime layers across CLI, sandbox, databases, proxy, and UI surfaces. |
| [windows-agent-interop-health](./skills/windows-agent-interop-health/SKILL.md) | stable | Diagnose Windows, WSL, and local agent boundary failures with executable health checks. |
| [windows-ai-devtool-repair](./skills/windows-ai-devtool-repair/SKILL.md) | stable | Repair Windows AI development toolchains when Python, Node, PowerShell, WSL, or local proxies drift. |
| [windows-shell-encoding-hygiene](./skills/windows-shell-encoding-hygiene/SKILL.md) | stable | Separate real command failures from PowerShell, Python, pytest, and UTF-8 or GBK environment noise. |
| [cross-runtime-path-resolution](./skills/cross-runtime-path-resolution/SKILL.md) | stable | Resolve executable and filesystem paths across Windows, WSL, Node, Python, PowerShell, desktop apps, and bridges. |
| [hermes-gateway-recovery](./skills/hermes-gateway-recovery/SKILL.md) | stable | Recover Hermes-style WSL gateways, bot connectors, fallback providers, proxy bridges, and stale sessions. |
| [bridge-endpoint-liveness-triage](./skills/bridge-endpoint-liveness-triage/SKILL.md) | stable | Diagnose bridge endpoints that look healthy while queues, logs, or sessions stop moving. |
| [evidence-first-local-ops](./skills/evidence-first-local-ops/SKILL.md) | stable | Debug local systems by ranking logs, process state, probes, config, UI status, and prior assumptions as evidence. |
| [provider-response-shape-probing](./skills/provider-response-shape-probing/SKILL.md) | stable | Classify provider health by usable JSON and output shape instead of status codes, labels, or generic probes. |
| [local-model-routing-evaluation](./skills/local-model-routing-evaluation/SKILL.md) | stable | Evaluate local router models by task-shaped probes, output shape, fallback behavior, and failure category. |
| [mcp-oauth-session-freshness](./skills/mcp-oauth-session-freshness/SKILL.md) | stable | Handle OAuth-backed MCP tools when CLI login succeeds but the active desktop session still has stale auth. |

## Validate

```bash
node tools/validate-skills.mjs
```

## Source

Split from Rui Workbench as a focused topic repository. Each repository is intentionally narrow so future agents can load one theme instead of a mixed catalog.
