# ADR-0009: arsenal reaches stores with the user's git credentials

## Context

A private store is cloned and updated only with credentials the hosting accepts. Users already reach
their hostings through git, with credentials kept by the GitHub CLI `gh` or Git Credential Manager,
or held in ssh keys.

## Decision

arsenal runs the user's git, which takes the credentials the user has configured; arsenal keeps no
secret and asks for no login.

## Alternatives Considered

- **A token in arsenal's configuration.** Rejected: a secret would lie in a further place, outside
  the stores the user's system keeps for secrets.
- **The user's git, and a token in arsenal's configuration where git has none.** Rejected: the same
  secret in a further place, and a further way of reaching a store to keep working.

## Consequences

- A store the user's git cannot clone, and has never cloned, gets no copy, and arsenal serves none
  of its items; what becomes of a copy once the hosting refuses access is open research R-2.
- git runs with its prompts off, since no person watches it: a login needing the person's input,
  such as a sign-in window or a key's passphrase, fails rather than waits.
- A missing or expired login is fixed with the user's own git tools; the health report names the
  command that logs in where the hosting is GitHub or GitLab.
- A machine with no git credentials configured, such as a fresh CI runner, reads no private store.
