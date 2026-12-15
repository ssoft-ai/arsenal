# Stores

Git repositories keeping resources, read from their copies on the user's disk
([ADR-0007](../adr/0007-git-stores.md)).

## Declaring a store

### STO-1. What a store is

Arsenal must take as a store any git repository a git URL reaches, on any hosting, laid out as the
requirement CAT-3 states. Arsenal must take a plugin a store's marketplace lists from another git
repository as a store of its own, at the tag or commit the listing names, or at the head of that
repository's default branch where it names none, and must read no plugin listed from a source other
than a git repository.

- Need: N-6
- Origin: [ADR-0007](../adr/0007-git-stores.md); the plugins a marketplace lists inferred from CAT-3
- Acceptance: Given a repository laid out as a Claude Code plugin on a hosting other than GitHub,
  when it is declared as a store in the general configuration, then the catalog holds its resources;
  given a store declared in the general configuration whose marketplace lists a plugin from another
  repository at a tag, when a session starts, then the catalog holds that plugin's resources as the
  tag holds them.

### STO-2. Configurations

Arsenal must read the stores of its general configuration in every session and the stores of a
project's configuration only in the sessions of that project, and must read no store a file inside
the project's repository declares.

- Need: N-6, N-12
- Origin: [ADR-0008](../adr/0008-store-configurations.md); owner, 2026-12-09
- Acceptance: Given a store `A` declared in the general configuration and a store `B` declared in
  the configuration of a project `P`, when a session starts in `P`, then the catalog holds the
  resources of `A` and of `B`; when a session starts in another project, then the catalog holds the
  resources of `A` and none of `B`; given a file inside a project's repository declaring a store in
  Arsenal's format, when a session starts in the project, then that store is not copied and the
  catalog holds none of its resources.

### STO-3. A store declared in several configurations

Arsenal must serve a store declared in the general configuration and in a project's configuration
with no resource repeated, at the tag or commit the project's configuration names, or the general
configuration names where the project's names none, or at the head of its default branch where no
configuration names any; declarations whose URLs name the same host and repository path declare the
same store.

- Need: N-12
- Origin: [ADR-0008](../adr/0008-store-configurations.md); the precedence of the project's
  configuration inferred from ADR-0008, which reads it only where the project is worked on
- Acceptance: Given a store declared in the general configuration with no tag and in a project's
  configuration with a tag, by URLs of different spelling, when a session starts in that project,
  then the catalog holds the store's resources with no resource repeated, as the tag holds them.

### STO-4. Pinning a version

Arsenal must take, with a declared store, an optional tag or commit, and serve the store's resources
at that tag or commit, or at the head of the store's default branch where none is named.

- Need: N-7
- Origin: owner, 2026-12-09
- Acceptance: Given a store declared in the general configuration with a tag, when a commit changing
  a skill is pushed to the store after the tag, then Arsenal serves the skill as the tag holds it.

### STO-5. The store's root tag

Arsenal must name a store's resources by the root tag `<store path>`, the path being the
repository's path on its hosting, such as `acme/ai-skills` or `group/subgroup/repo`, with the
hosting's name before it where several declared stores share it, and by the path from the
repository's root.

- Need: N-1
- Origin: inferred from CAT-9
- Acceptance: Given a skill at `skills/review` in the store `acme/ai-skills` declared in the general
  configuration, when it is searched, then the result names it
  `<store acme/ai-skills>/skills/review`.

## The copy

### STO-6. Serving from the copy

Arsenal must search and load a store's resources from its copy on the user's disk, and hand over, on
a load, a folder inside that copy.

- Need: N-1, N-2
- Origin: [ADR-0007](../adr/0007-git-stores.md)
- Acceptance: Given a store's skill whose instructions name a script of its folder, when the skill
  is loaded, then the folder handed over is inside the copy and holds the script.

### STO-7. The first copy

Arsenal must make a store's first copy without delaying any search or load, and serve the store's
resources from the first search after the copy is made; until then it answers from the other
sources, and health monitoring names the store as being copied.

- Need: N-6, N-9
- Origin: owner, 2026-12-15
- Acceptance: Given a store declared in the general configuration and not yet copied, when a search
  runs before the copy is made, then it answers from the other sources at once and health monitoring
  names the store as being copied; when a search runs after the copy is made, then its answer holds
  the store's matching resources.

### STO-8. Updating at the start of a session

Arsenal must update every copy to the tag, commit or branch head the requirement STO-4 names at the
start of a session, without delaying a search on the update, and answer from the updated copy as
soon as the update ends.

- Need: N-6
- Origin: owner, 2026-12-09
- Acceptance: Given a copy of an unpinned store behind the store's default branch, when a session
  starts and a search runs before the update ends, then the search answers from the copy as it
  stood; given the same session, when a search runs after the update ends, then it answers from
  the head of that branch.

### STO-9. Updating on command

Arsenal must update every copy to the tag, commit or branch head the requirement STO-4 names when
the user asks for it through a plugin command of the kind the requirement INV-1 names, where the
probe the requirement INV-5 names shows that kind working under the agent.

- Need: N-6
- Origin: owner, 2026-12-09; under Codex `open: R-3`
- Acceptance: Given a session of Claude Code and a copy of an unpinned store behind the store's
  default branch, when the user asks for an update, then the next search answers from the head
  of that branch.

### STO-10. A failure keeps the copy serving

Arsenal must keep serving a store's copy when an update fails, a refused access included, and tell
the user, in the console and in health monitoring, that the store is not being updated.

- Need: N-9
- Origin: owner, 2026-12-09; a refused access owner, 2026-12-14; the console notice under Codex
  `open: R-3`
- Acceptance: Given a copy and no network, when a session of Claude Code starts, then the copy's
  resources are served, the console names the store as not updated, and health monitoring does too.

### STO-11. A store's failure stops nothing else

Arsenal must keep serving every other source when git, the network or a store fails.

- Need: N-9
- Origin: owner, 2026-12-09
- Acceptance: Given git missing from the machine, when a session starts, then the resources of the
  agent's and the project's folders are served.

### STO-12. A refused access

Arsenal must keep a store's copy on the disk, at the tag or commit it last reached, and keep serving
its resources, when the hosting refuses the user access to the store, whether access was taken away
or a login expired.

- Need: N-9
- Origin: owner, 2026-12-14
- Acceptance: Given a copy of a store and a hosting that now refuses the user access to it, when a
  session of Claude Code starts, then the copy stands on the disk at the commit it stood at, its
  resources are served, and health monitoring names the store with git's reason.

## Access

### STO-13. The user's git

Arsenal must reach a store only through the user's git and its configured credentials, running git
with its prompts off, keep no secret, and ask for no login.

- Need: N-10
- Origin: [ADR-0009](../adr/0009-credentials-from-the-users-git.md)
- Acceptance: Given a private store the user's git can clone, when it is declared in the general
  configuration, then Arsenal copies it, and Arsenal's files on the disk hold no credential; given a
  private store declared in the general configuration with no credentials configured for its
  hosting, when a session starts, then no prompt and no browser window opens, and health monitoring
  names the store.

### STO-14. Access is the repository's availability

Arsenal must make no copy, and serve no resource, of a store it has never copied and the user's git
cannot clone.

- Need: N-6
- Origin: [ADR-0007](../adr/0007-git-stores.md)
- Acceptance: Given a store whose repository the user's git cannot reach, when it is declared in the
  general configuration, then no copy of it is made, the catalog holds none of its resources, and
  health monitoring names the store.

### STO-15. Read only

Arsenal must push nothing to a store's remote repository.

- Need: N-7
- Origin: owner, 2026-12-09
- Acceptance: Given the refs of a store's remote repository before a session, when the session
  ends, then the refs are unchanged.
