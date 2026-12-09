# ADR-0010: the health report is part of arsenal

## Context

A user cannot see what their AI arsenal holds, what it adds to every request, what goes unused and
what is broken. A separate project, `ssoft-ai/plugin-audit`, was planned to report what each plugin
adds to every request and which plugins go unused, and no work on its planned report was done.
arsenal reads every source of items and serves the loads made through it (ADR-0001).

## Decision

Reporting the arsenal's health is part of arsenal, and the planned report of the project
plugin-audit - what each plugin adds to every request and which plugins go unused - belongs to it.
The inventory, the record of use and the state of the stores are reported under any agent. What an
agent's own mechanisms add to every request - under Claude Code its plugins' hooks, its MCP servers'
instructions and its listing of skills and agents - is measured in arsenal's plugin for that agent.

## Alternatives Considered

- **A separate project plugin-audit.** Rejected: it would read the same sources again, and it
  could not see the loads arsenal serves, which tell what goes unused.

## Consequences

- arsenal records every load it serves, on the user's disk, to tell what goes unused; an item used
  through the agent's own mechanisms - its own skill listing, a plugin command the person types -
  never reaches that record and may be reported as unused; for a plugin, the agent's own record of
  when it was last used narrows that, where the research R-4 finds it readable.
- The record of use stays on the machine it was made on: an item used only on another machine is
  reported unused here.
- What an agent's own mechanisms cost is measured for each agent, in its plugin, apart from the code
  finding and serving items (C-2); what each agent's plugin can measure is settled by a probe (R-4),
  Codex's included.
- arsenal takes on the scope of the project plugin-audit and a measuring layer in each agent's
  plugin.
- The report is given on request; whether the session-start notice of a newly enabled plugin against
  a list the user approved, and the periodic session-start check of unused plugins, as the project
  plugin-audit planned them, carry over is left to the owner, open under the research R-5.
