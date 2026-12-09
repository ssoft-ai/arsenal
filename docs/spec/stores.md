# Stores

Git repositories keeping items for a team or a company, read from their copies on the user's disk
([ADR-0007](../adr/0007-git-stores.md)).

## Declaring a store

### STO-1. What a store is

arsenal must take as a store any git repository a git URL reaches, on any hosting, laid out as the
requirement CAT-3 states. arsenal must take a plugin a store's marketplace lists from another git
repository as a store of its own, at the tag or commit the listing names, or at the head of that
repository's default branch where it names none, and must read no plugin listed from a source other
than a git repository.

- Need: N-6
- Origin: [ADR-0007](../adr/0007-git-stores.md); the plugins a marketplace lists inferred from CAT-3
- Acceptance: Given a repository laid out as a Claude Code plugin on a hosting other than GitHub,
  when it is declared as a store in the general configuration, then the catalog holds its items;
  given a store declared in the general configuration whose marketplace lists a plugin from another
  repository at a tag, when a session starts, then the catalog holds that plugin's items as the tag
  holds them.

### STO-2. Configurations

arsenal must read the stores of its general configuration in every session and the stores of a
project's configuration only in the sessions of that project, and must read no store a file inside
the project's repository declares.

- Need: N-6, N-12
- Origin: [ADR-0008](../adr/0008-store-configurations.md); owner, 2026-12-09
- Acceptance: Given a store `A` declared in the general configuration and a store `B` declared in
  the configuration of a project `P`, when a session starts in `P`, then the catalog holds the items
  of `A` and of `B`; when a session starts in another project, then the catalog holds the items of
  `A` and none of `B`; given a file inside a project's repository declaring a store in arsenal's
  format, when a session starts in the project, then that store is not copied and the catalog holds
  none of its items.

### STO-3. A store declared in several configurations

arsenal must serve a store declared in the general configuration and in a project's configuration
with no item repeated, at the tag or commit the project's configuration names, or the general
configuration names where the project's names none, or at the head of its default branch where no
configuration names any; declarations whose URLs name the same host and repository path declare the
same store.

- Need: N-12
- Origin: [ADR-0008](../adr/0008-store-configurations.md); the precedence of the project's
  configuration inferred from ADR-0008, which reads it only where the project is worked on
- Acceptance: Given a store declared in the general configuration with no tag and in a project's
  configuration with a tag, by URLs of different spelling, when a session starts in that project,
  then the catalog holds the store's items with no item repeated, as the tag holds them.

### STO-4. Pinning a version

arsenal must take, with a declared store, an optional tag or commit, and serve the store's items at
that tag or commit, or at the head of the store's default branch where none is named.

- Need: N-7
- Origin: owner, 2026-12-09
- Acceptance: Given a store declared in the general configuration with a tag, when a commit changing
  a skill is pushed to the store after the tag, then arsenal serves the skill as the tag holds it.

### STO-5. The store's root tag

arsenal must name a store's items by the root tag `<store path>`, the path being the repository's
path on its hosting, such as `acme/ai-skills` or `group/subgroup/repo`, with the hosting's name
before it where several declared stores share it, and by the path from the repository's root.

- Need: N-1
- Origin: inferred from CAT-9
- Acceptance: Given a skill at `skills/review` in the store `acme/ai-skills` declared in the general
  configuration, when it is searched, then the result names it
  `<store acme/ai-skills>/skills/review`.

## The copy

### STO-6. Serving from the copy

arsenal must search and load a store's items from its copy on the user's disk, and hand over, on a
load, a folder inside that copy.

- Need: N-1, N-2
- Origin: [ADR-0007](../adr/0007-git-stores.md)
- Acceptance: Given a store's skill whose instructions name a script of its folder, when the skill
  is loaded, then the folder handed over is inside the copy and holds the script.

### STO-7. The first copy

arsenal must make a store's first copy before it answers the first search after the store is
declared, waiting no longer than its setting `ARSENAL_FIRST_COPY_TIMEOUT` gives, or 30 seconds
where the setting is absent, and once that time has passed, answer from the other sources.

- Need: N-6, N-9
- Origin: owner, 2026-12-09; the bound on the wait inferred from N-9
- Acceptance: Given a store declared in the general configuration and not yet copied, when the first
  search runs, then its answer holds the store's matching items; given a hosting that does not
  answer, when the first search runs, then it answers from the other sources once the time the
  setting gives has passed.

### STO-8. Updating at the start of a session

arsenal must update every copy to the tag, commit or branch head the requirement STO-4 names at the
start of a session, without delaying a search on the update, and answer from the updated copy as
soon as the update ends.

- Need: N-6
- Origin: owner, 2026-12-09
- Acceptance: Given a copy of an unpinned store behind the store's default branch, when a session
  starts and a search runs before the update ends, then the search answers from the copy as it
  stood; given the same session, when a search runs after the update ends, then it answers from
  the head of that branch.

### STO-9. Updating on command

arsenal must update every copy to the tag, commit or branch head the requirement STO-4 names when
the person asks for it through a plugin command of the kind the requirement INV-1 names, where the
probe the requirement INV-5 names shows that kind working under the agent.

- Need: N-6
- Origin: owner, 2026-12-09; under Codex `open: R-3`
- Acceptance: Given a session of Claude Code and a copy of an unpinned store behind the store's
  default branch, when the person asks for an update, then the next search answers from the head
  of that branch.

### STO-10. A failure keeps the copy serving

arsenal must keep serving a store's copy when an update fails, apart from a refused access as the
research R-2 settles it, and tell the person, in the console and in the health report, that the
store is not being updated.

- Need: N-9
- Origin: owner, 2026-12-09; a refused access, and whether it can be told apart from other
  failures, `open: R-2`; the console notice under Codex `open: R-3`
- Acceptance: Given a copy and no network, when a session of Claude Code starts, then the copy's
  items are served, the console names the store as not updated, and the health report does too.

### STO-11. A store's failure stops nothing else

arsenal must keep serving every other source when git, the network or a store fails.

- Need: N-9
- Origin: owner, 2026-12-09
- Acceptance: Given git missing from the machine, when a session starts, then the items of the
  agent's and the project's folders are served.

### STO-12. A refused access

arsenal must treat a store's copy whose access the hosting refuses as the research R-2 decides,
access taken away from the user and a login that expired alike falling under that research.

- Need: N-6, N-9
- Origin: `open: R-2`

## Access

### STO-13. The user's git

arsenal must reach a store only through the user's git and its configured credentials, running git
with its prompts off, keep no secret, and ask for no login.

- Need: N-10
- Origin: [ADR-0009](../adr/0009-credentials-from-the-users-git.md)
- Acceptance: Given a private store the user's git can clone, when it is declared in the general
  configuration, then arsenal copies it, and arsenal's files on the disk hold no credential; given a
  private store declared in the general configuration with no credentials configured for its
  hosting, when a session starts, then no prompt and no browser window opens, and the health report
  names the store.

### STO-14. Access is the hosting's

arsenal must make no copy, and serve no item, of a store it has never copied and the user's git
cannot clone.

- Need: N-6
- Origin: [ADR-0007](../adr/0007-git-stores.md)
- Acceptance: Given a store the hosting grants the user no access to, when it is declared in the
  general configuration, then no copy of it is made, the catalog holds none of its items, and the
  health report names the store.

### STO-15. Read only

arsenal must push nothing to a store's remote repository.

- Need: N-7
- Origin: owner, 2026-12-09
- Acceptance: Given the refs of a store's remote repository before a session, when the session
  ends, then the refs are unchanged.

## Open research

### R-2. A refused access

The answer depends on how items reach the user. An item delivered to the disk stays there; an item
read on every load from a remote store - the later kind of store the decision ADR-0007 leaves room
for - can stop being served at once. Yet a person may ask the agent to read any item and write it to
a file, so no way of delivery takes back what was read.

The research compares delivery to the disk with remote delivery: what a refused access means in
each, how scripts and the folder `references/` work in each, and what the person sees. It also
establishes whether a refused access can be told apart at all: a hosting may answer alike for a
repository the user has no access to, a missing login and a deleted repository. Its conditions:
the rule stays simple, and a failure of git stops no other source (STO-11).
