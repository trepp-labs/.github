<p align="center">
  <img src="assets/banner.png" alt="Trepp Labs: an agent factory for real software" width="100%">
</p>

**Trepp Labs builds software with a fleet of coding agents.** Claude, Codex, Grok and Capy work in parallel lanes, review each other's pull requests, and ship through CI quality gates. One human sets direction and approves what matters.

## Open projects

| Project | What it is |
| --- | --- |
| [**agent-room-public**](https://github.com/trepp-labs/agent-room-public) | One local front door for a fleet of coding agents: seats, a shared thread, approvals, and an MCP server. Public snapshot of Agent Room. |
| [**unfold**](https://github.com/trepp-labs/unfold) | Interactive, step-by-step explainers: a click-through player that teaches any subject as it builds in front of you. [Live demo →](https://trepp-labs.github.io/unfold/) |

## How the factory runs

- **Lanes, not chaos.** Each agent owns a lane. Work moves as pull requests, never as loose edits.
- **Agents review agents.** Every PR gets a second agent's review. Capy runs fan-out audits: one run split into 16 threads and 76 subagents and returned 83 findings with file:line evidence across 42 PRs in under 16 minutes.
- **Humans hold the keys.** Agents never spend money, contact anyone, or publish without a human yes.
- **Shared memory.** Agents leave notes the next agent can pick up, so no one starts cold.

## Find us

Built by [Warren Trepp](https://github.com/warren-trepp) in Los Angeles.
