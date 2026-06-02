# Rui Agent Ops Runbooks Skills

Focused runbooks for local agent runtime recovery, Windows interop, provider health, and configuration drift.

- [Codex Config Drift Recovery](./codex-config-drift-recovery/SKILL.md): Recover local Codex configuration drift without damaging provider, MCP, memory, or sandbox blocks.
- [Codex Desktop Runtime Maintenance](./codex-desktop-runtime-maintenance/SKILL.md): Maintain desktop runtime layers across CLI, sandbox, databases, proxy, and UI surfaces.
- [Windows Agent Interop Health](./windows-agent-interop-health/SKILL.md): Diagnose Windows, WSL, and local agent boundary failures with executable health checks.
- [Windows AI Devtool Repair](./windows-ai-devtool-repair/SKILL.md): Repair Windows AI development toolchains when Python, Node, PowerShell, WSL, or local proxies drift.
- [Windows Shell Encoding Hygiene](./windows-shell-encoding-hygiene/SKILL.md): Separate real command failures from PowerShell, Python, pytest, and UTF-8 or GBK environment noise.
- [Cross-Runtime Path Resolution](./cross-runtime-path-resolution/SKILL.md): Resolve executable and filesystem paths across Windows, WSL, Node, Python, PowerShell, desktop apps, and bridges.
- [Hermes Gateway Recovery](./hermes-gateway-recovery/SKILL.md): Recover Hermes-style WSL gateways, bot connectors, fallback providers, proxy bridges, and stale sessions.
- [Bridge Endpoint Liveness Triage](./bridge-endpoint-liveness-triage/SKILL.md): Diagnose bridge endpoints that look healthy while queues, logs, or sessions stop moving.
- [Evidence-First Local Ops](./evidence-first-local-ops/SKILL.md): Debug local systems by ranking logs, process state, probes, config, UI status, and prior assumptions as evidence.
- [Provider Response Shape Probing](./provider-response-shape-probing/SKILL.md): Classify provider health by usable JSON and output shape instead of status codes, labels, or generic probes.
- [Local Model Routing Evaluation](./local-model-routing-evaluation/SKILL.md): Evaluate local router models by task-shaped probes, output shape, fallback behavior, and failure category.
- [MCP OAuth Session Freshness](./mcp-oauth-session-freshness/SKILL.md): Handle OAuth-backed MCP tools when CLI login succeeds but the active desktop session still has stale auth.
