# ADR-0007: a store is a git repository read from a clone on the user's disk

## Context

A team or a company keeps items for its people and grants access to them by group and by person; a
company keeps several such sets for different audiences. A skill's instructions name files of its
folder - the folder `references/`, scripts, templates - which the agent reads and runs with its own
file and shell tools, and those tools reach only the disk.

## Decision

A store is a git repository on any hosting, and access to a store is the hosting's access to that
repository. arsenal reads a store from a clone on the user's disk, made and updated with the user's
own git. arsenal reads every store through a common interface, so a later kind of store - a server
of its own with single sign-on and rights per item, or a remote skill server (ADR-0005) - joins
without changing search or load.

## Alternatives Considered

- **A server of arsenal's own now.** Rejected: sign-on, rights, review and hosting would all have to
  be built and run, while git hostings already grant access and review changes.
- **Items served as text from a remote MCP server.** Rejected as the kind of store now: a skill
  would arrive as text alone, with no folder for its scripts and its folder `references/` to be read
  and run from; a remote skill server stays a later kind (ADR-0005).

## Consequences

- Access is granted per repository: items for different audiences go to different repositories.
- Access decides what reaches the user, not what stays secret: an item once on the disk may be
  copied.
- Search runs on the disk, with no request to the hosting per query, and keeps working offline.
- The user's machine needs git, and disk space for every store's clone.
- What becomes of a copy once the hosting refuses access stays open research R-2, which weighs
  delivery to the disk against a later remote kind of store.
