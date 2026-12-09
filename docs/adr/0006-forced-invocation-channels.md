# ADR-0006: forced invocation goes through a plugin command and an MCP prompt

## Context

A person wants to call a named item - a skill, an agent or a command from any source of the catalog
- without relying on the model's search. Agents offer different ways in: a command of a plugin is
called by `/`, an MCP client may show an MCP prompt as a command of its own, and Skills over MCP
asks the person on every load from a plugin's server (ADR-0005). A feature ships only where it works
under every supported agent (the constraint C-1).

## Decision

arsenal offers forced invocation through a command in its plugin for each agent,
`/arsenal:use <name> [task]`, and through an MCP prompt any MCP client may show. A channel counts
under a supported agent only where a probe shows it working there; the plugin for that agent offers
its command only there, and the MCP prompt stays offered to every MCP client.

## Alternatives Considered

- **The MCP prompt alone.** Rejected: its name differs from client to client - under Claude Code it
  carries the plugin's and the server's names - and no run has shown whether Codex offers it.
- **A phrase in the request, such as "use the skill X".** Rejected: the model may not act on it, so
  the call is not forced.
- **Skills over MCP.** Rejected for now, by ADR-0005.

## Consequences

- Under Claude Code the call is reachable by the short command name `/arsenal:use`.
- Each agent's plugin carries a further command to keep in step with the MCP prompt.
- The decision assumes Codex offers the plugin command or the MCP prompt; where the probe finds no
  channel, forced invocation is revisited against the constraint C-1.
