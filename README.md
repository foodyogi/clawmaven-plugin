# ClawMaven Plugin for Claude Code

ClawMaven is a pre-deployment AI agent governance platform that helps teams ship AI agents safely. It audits your agent configurations for governance gaps — missing approval gates, uncapped budgets, unauthenticated tool connections, absent audit logging — scores your overall governance posture on an A–F scale, and generates signed trust manifests. Governance checks happen where you build, not after you ship.

**The audit and the posture score are free and need no account.** In Claude Code they read your project's files. In a Claude chat, paste or upload your agent's config, or just describe the agent. A paid ClawMaven plan adds saved governance profiles, budget cap checks and signed trust manifests.

ClawMaven governs the AI agents you build, not the coding tool you build them with. Existing governance plugins like protect-mcp secure your Claude Code session — signing tool calls and enforcing Cedar policies within your editor. ClawMaven operates upstream: it audits, scores, and validates the governance posture of the agents your team ships to production. Pre-deployment governance design, not runtime enforcement.

## Installation

**Claude app:** add ClawMaven from the Claude plugin directory, then ask "How safe is my AI agent?" and paste its config or describe it.

**Claude Code CLI:** load the plugin from this repo:

```bash
git clone https://github.com/foodyogi/clawmaven-plugin.git
claude --plugin-dir ./clawmaven-plugin
```

Then run `/clawmaven:posture-score` in your agent project. You can skip the ClawMaven sign-in.

To use saved profiles and signed manifests, run `/mcp`, select `clawmaven` and sign in. This needs a paid ClawMaven plan (Builder, Team or Enterprise). See [clawmaven.com/pricing](https://clawmaven.com/pricing).

## Available Skills

| Skill | Invocation | Plan | Description |
|---|---|---|---|
| Governance Audit | `/clawmaven:governance-audit` | Free | Finds missing approval gates, budget caps, memory policies, logging and authentication, with the evidence and a fix for each. |
| Posture Score | `/clawmaven:posture-score` | Free | Estimates an A-F grade across tool access, budget, logging, approval gates and memory policy. |
| Config Governance | *(contextual, no slash command)* | Free | Points out governance gaps as you edit agent configs, MCP server definitions and tool files. |
| Trust Manifest | `/clawmaven:trust-manifest` | Paid | Creates a signed, time-limited trust manifest from a saved ClawMaven profile. |

## MCP Server

Optional, for paid plans. The plugin defines a connection to the ClawMaven MCP server:

| Property | Value |
|---|---|
| Server name | `clawmaven` |
| Transport | `url` (HTTP/SSE) |
| Endpoint | `https://clawmaven.com/mcp` |
| Authentication | OAuth — connect your ClawMaven account when prompted |

**Exposed tools:**

- `list_governance_profiles`: list your saved profiles and their IDs
- `get_posture_score`: score a saved profile
- `get_effective_policy`: read the policy a saved profile sets for an agent
- `check_budget_cap`: check a run's spend against the per-run cap
- `record_monthly_spend`: record spend against the monthly cap
- `generate_trust_manifest`: create a signed trust manifest from a saved profile

The MCP connection is defined in `.mcp.json` at the project root and is loaded automatically by Claude Code when the plugin is active.

## Requirements

- Claude Code (CLI, desktop app, or IDE extension)
- For saved profiles and signed manifests only: a paid ClawMaven plan ([clawmaven.com/pricing](https://clawmaven.com/pricing))

## Learn More

Visit [clawmaven.com](https://clawmaven.com) for documentation, pricing, and the ClawMaven trust manifest registry.

## License

MIT — Copyright (c) 2026 Master 22 Solutions
