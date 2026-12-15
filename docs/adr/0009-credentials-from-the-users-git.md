# ADR-0009: Arsenal reaches stores with the user's git credentials

## Context

A private store is cloned and updated only with credentials the hosting accepts. Users already reach
their hostings through git, with credentials kept by the GitHub CLI `gh` or Git Credential Manager,
or held in ssh keys.

## Decision

Arsenal runs the user's git, which takes the credentials the user has configured; Arsenal keeps no
secret and asks for no login.

## Alternatives Considered

- **A token in Arsenal's configuration.** Rejected: a secret would lie in a further place, outside
  the stores the user's system keeps for secrets.
- **The user's git, and a token in Arsenal's configuration where git has none.** Rejected: the same
  secret in a further place, and a further way of reaching a store to keep working.

## Consequences

- A store the user's git cannot clone, and has never cloned, gets no copy, and Arsenal serves none
  of its resources; a copy made before the hosting refused access stays and is served (ADR-0007).
- git runs with its prompts off, since no user watches it: a login needing the user's input,
  such as a sign-in window or a key's passphrase, fails rather than waits.
- A missing or expired login is fixed with the user's own git tools; health monitoring names the
  command that logs in where the hosting is GitHub or GitLab.
- A machine with no git credentials configured, such as a fresh CI runner, reads no private store.
