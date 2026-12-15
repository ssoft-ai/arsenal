# ADR-0004: Arsenal reads the layouts agents already use

## Context

Resources lie in folders laid out by the agents' own formats: an Agent Skills folder, a Claude Code
or Codex plugin, a marketplace listing plugins, and the agents' own folders of skills, agents and
commands. Repositories in use - `ssoft-ai/sdlc`, `ssoft-ai/marketplace`, other repositories holding
skills, agents and commands - follow these layouts. Arsenal reads the same folders locally and in
git stores.

## Decision

Arsenal reads resources in the layouts their agents already use - an Agent Skills folder, a plugin,
a marketplace, an agent's own folders - and defines no manifest or layout of its own.

## Alternatives Considered

- **A manifest of Arsenal's own in each store.** Rejected: every existing repository would have to
  be rewritten before Arsenal could serve it, and the same resources would be described for the
  agent and again for Arsenal.

## Consequences

- A repository already laid out as an Agent Skills folder, a Claude Code or Codex plugin or a
  marketplace serves as a store with no change.
- Arsenal follows each change of the agents' formats; a resource in a layout Arsenal does not read
  stays out of the catalog.
- Arsenal can attach nothing of its own to a resource, such as an audience or a label, beyond what
  the agent's format holds.
