---
description: Generate a signed trust manifest for an AI agent from a saved ClawMaven governance profile. Needs a paid ClawMaven plan. Use when the user asks for a trust manifest or signed proof of an agent's governance settings.
allowed-tools: [Read, Glob, Grep]
---

## Instructions

A signed manifest is made by the ClawMaven server from a governance profile saved in the user's ClawMaven account. It is not built from this project's files, so do not present it as a scan of them.

1. **Check the connection.** If the ClawMaven MCP server is not connected, say: "Signed manifests need a paid ClawMaven plan. Connect clawmaven from the plugin's Connectors tab, or in Claude Code run /mcp and sign in: https://clawmaven.com/pricing". Mention that `/clawmaven:governance-audit` and `/clawmaven:posture-score` are free and need no account, then stop. Never write an unsigned or made-up manifest in its place.

2. **Choose the profile.** Call the ClawMaven MCP server's `list_governance_profiles` tool (in Claude Code its tools start with `mcp__plugin_clawmaven_clawmaven__`). If there is more than one, ask the user which to use. If there are none, or the chosen one has `configured: false`, tell the user to set it up at https://clawmaven.com first, then stop.

3. **Get the agent ID.** Use the one the user gave, or suggest the agent's name from the project config and ask them to confirm it.

4. **Generate it.** Call `generate_trust_manifest` with `profileId` and `agentId`. Add `ttlSeconds` (1 to 86400) only if the user wants a different validity. The default is 3600 seconds, and the longest is 24 hours.

5. **Offer to save it** as `trust-manifest.json` in the project root, or in `governance/` if that folder exists. Ask the user to confirm the location before writing. Save the response exactly as returned, because any change breaks the signature.

6. **Summarize** only what the response contains, such as the manifest ID, expiry, posture grade, allowed tools and budget cap. Point out when it expires, and that a new one is needed after that or after the profile changes.
