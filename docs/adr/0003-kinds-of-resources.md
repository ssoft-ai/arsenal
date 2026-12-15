# ADR-0003: Arsenal serves skills, agents and commands from a common catalog

## Context

The user's arsenal holds more than skills: agents a model hands a task to, commands a user calls,
tools of MCP servers, hooks, output styles and agent settings. Arsenal is the single access point
to that Arsenal (ADR-0001), yet these kinds reach an agent in different ways. A skill, an agent or
a command is text the agent reads during a session. A tool of an MCP server is called, not read.
A hook, an output style or a setting acts only once installed into the agent before the session
starts.

## Decision

Arsenal serves skills, agents and commands from its first version, all from a common catalog in
which every resource carries its kind; search and load take no kind-specific input, so adding a kind
changes the input of no tool. Tools of MCP servers are served later, through Arsenal acting as a
proxy. Hooks, output styles and agent settings are not served in the first version, and are
revisited once git stores are in use.

## Alternatives Considered

- **Skills only.** Rejected: agents and commands would stay outside the single access point.
- **A catalog and tools of their own per kind.** Rejected: every kind added would add tools whose
  descriptions take the context of every session, and the model would have to know the kind
  before searching.
- **Tools of MCP servers in the first version.** Rejected for now: serving a tool means forwarding
  its calls, a mechanism of its own beside reading text; the decision assumes the text kinds carry
  most of a user's arsenal, and is revisited on the owner's word once the text kinds are served.
- **Hooks, output styles and settings in the first version.** Rejected for now: they act only when
  installed before the session starts, which is the work of an agent's plugin manager rather than
  of serving during a session.

## Consequences

- A search returns resources of every kind together, so each result has to name its kind; resources
  of every kind compete for the same places among the results, and the model cannot narrow a search
  to a kind.
- Loading differs by kind: the load of a skill hands over its instructions and its folder, of an
  agent its prompt, tools and model, of a command its text.
- Hooks, output styles and settings stay with plugins and marketplaces; health monitoring shows
  what hooks add to every request, as far as a plugin can measure it.
- How Arsenal proxies MCP tools is to be decided by a later ADR.
