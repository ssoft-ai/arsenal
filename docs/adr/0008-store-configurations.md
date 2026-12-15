# ADR-0008: the user declares stores in Arsenal's general and project configurations

## Context

A user works on several projects, and a store is wanted in some of them and not in others. A
declaration inside a project's repository would let a repository the user cloned make Arsenal clone
further repositories with the user's credentials and serve their resources to the agent. Each agent
keeps settings in its own files and format, and the code finding and serving resources reads no
setting of a particular agent (C-2).

## Decision

The user declares stores in configuration files of Arsenal's own: the general configuration, read
in every session, and a project's configuration, read only in the sessions of that project and kept
outside the project's repository. The Arsenal serving a session reads them together; a file inside
a project's repository declares no store.

## Alternatives Considered

- **The agents' own settings files.** Rejected: the same stores would be declared again in each
  agent's own format, while Arsenal serves the same stores under every agent (N-3).
- **A managed level apart from the user's.** Rejected by the owner, 2026-12-09: the administrator
  and the user manage the same configurations.
- **A file in the project's repository.** Rejected by the owner, 2026-12-09: whoever commits to the
  repository would make Arsenal clone repositories with the user's credentials.
- **A separate Arsenal for each configuration.** Rejected: the agent would see a search and a load
  tool from each, each adding its instructions and its reminder to every request, the model would
  choose where to search, and each would read the agent's own folders, repeating their resources.

## Consequences

- A store declared in a project's configuration serves only the sessions of that project.
- A store declared in several configurations is read with no resource repeated.
- Lists only add up: a project's configuration cannot take a store of the general configuration
  away.
- A store wanted by every user of a project is declared by each of them.
- A further Arsenal installed under another name keeps working beside the first, with its own tools.
- Arsenal fixes where the general configuration and the projects' configurations lie on each system.
