# ADR-0002: Arsenal is a separate project started from an empty repository

## Context

skill-router 0.4.0 is an MCP server serving skills from local folders under Claude Code and Codex,
installed by its users from the `ssoft-ai` marketplace. Arsenal adds kinds of resources beyond
skills, git stores, forced invocation and health monitoring (ADR-0001). skill-router's code is built
around skills alone and local folders.

## Decision

Arsenal is a project of its own, `ssoft-ai/arsenal`, started from an empty repository: its
requirements and decisions come first, and its code is written anew against them. A part of
skill-router enters Arsenal only once verified against Arsenal's requirements. skill-router is
not renamed; it keeps working for its users and receives fixes only, until Arsenal replaces it.

## Alternatives Considered

- **Rename skill-router to Arsenal.** Rejected: every skill-router user would have to reinstall the
  plugin under a new name in the release adding agents, while a separate project leaves their
  installation working.
- **Start Arsenal from skill-router's history.** Rejected: the code would carry a structure built
  for skills alone and local folders, while Arsenal's structure is to be built for a catalog of
  kinds and for stores from the first commit.
- **Depend on skill-router as a library.** Rejected: search and load would have to be generalised to
  kinds in skill-router and Arsenal at once.

## Consequences

- A skill-router user still moves to Arsenal once it replaces skill-router: a new plugin to
  install, and settings renamed to `ARSENAL_*`; the separate project defers that step rather than
  removing it.
- skill-router and Arsenal coexist while Arsenal grows; a session with skill-router and Arsenal
  installed offers a search of each over the same skills.
- skill-router's tests and evaluations do not carry over by themselves: a part carried over brings
  the tests that verify it.
- skill-router's open work on agents belongs to Arsenal's catalog of kinds.
