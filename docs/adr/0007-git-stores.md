# ADR-0007: a store is a git repository read from a clone on the user's disk

## Context

Resources lie in git repositories, each reachable by some users and not by others, and a user
reaches several such repositories. A skill's instructions name files of its folder - the folder
`references/`, scripts, templates - which the agent reads and runs with its own file and shell
tools, and those tools reach only the disk.

## Decision

A store is a git repository on any hosting, and a store is available to a user exactly when the
user's git reaches its repository. Arsenal reads a store from a clone on the user's disk, made and
updated with the user's own git. Arsenal reads every store through a common interface, so a later
kind of store - a remote skill server (ADR-0005) - joins without changing search or load.

## Alternatives Considered

- **A server of Arsenal's own.** Rejected: sign-on, rights, review and hosting would all have to be
  built and run, while git hostings already decide who reaches a repository and review changes.
- **Resources served as text from a remote MCP server.** Rejected as the kind of store now: a skill
  would arrive as text alone, with no folder for its scripts and its folder `references/` to be read
  and run from; a remote skill server stays a later kind (ADR-0005).

## Consequences

- Availability is per repository: resources for different users go to different repositories.
- Access decides what reaches the user, not what stays secret: a resource once on the disk may be
  copied.
- Search runs on the disk, with no request to the hosting per query, and keeps working offline.
- The user's machine needs git, and disk space for every store's clone.
- A copy stays on the disk once the hosting refuses access, and its resources stay served at the
  version it last reached (STO-12): keeping a resource secret after delivery is left to means
  outside Arsenal, such as encryption.
