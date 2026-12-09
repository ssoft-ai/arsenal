# ADR-0004: arsenal reads the layouts agents already use

## Context

Items lie in folders laid out by the agents' own formats: an Agent Skills folder, a Claude Code or
Codex plugin, a marketplace listing plugins, and the agents' own folders of skills, agents and
commands. Repositories in use - `ssoft-ai/sdlc`, `ssoft-ai/marketplace`, the repositories companies
keep for their teams - follow these layouts. arsenal reads the same folders locally and in team
stores.

## Decision

arsenal reads items in the layouts their agents already use - an Agent Skills folder, a plugin, a
marketplace, an agent's own folders - and defines no manifest or layout of its own.

## Alternatives Considered

- **A manifest of arsenal's own in each store.** Rejected: every existing repository would have to
  be rewritten before arsenal could serve it, and the same items would be described for the
  agent and again for arsenal.

## Consequences

- A repository already laid out as an Agent Skills folder, a Claude Code or Codex plugin or a
  marketplace serves as a store with no change.
- arsenal follows each change of the agents' formats; an item in a layout arsenal does not read
  stays out of the catalog.
- arsenal can attach nothing of its own to an item, such as an audience or a label, beyond what the
  agent's format holds.
