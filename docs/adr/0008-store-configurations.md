# ADR-0008: the user declares stores in arsenal's general and project configurations

## Context

A person works on several projects, and a team's stores are wanted in some of them and not in
others. A declaration inside a project's repository would let a repository the user cloned make
arsenal clone further repositories with the user's credentials and serve their items to the agent.
An administrator setting up a company's machines does what the user of each machine does. Each agent
keeps settings in its own files and format, and the code finding and serving items reads no setting
of a particular agent (C-2).

## Decision

The user declares stores in configuration files of arsenal's own: the general configuration, read
in every session, and a project's configuration, read only in the sessions of that project and kept
outside the project's repository. The arsenal serving a session reads them together; a file inside
a project's repository declares no store.

## Alternatives Considered

- **The agents' own settings files.** Rejected: the same stores would be declared again in each
  agent's own format, while arsenal serves the same stores under every agent (N-3).
- **A managed level apart from the user's.** Rejected by the owner, 2026-12-09: the administrator
  and the user manage the same configurations.
- **A file in the project's repository.** Rejected by the owner, 2026-12-09: whoever commits to the
  repository would make arsenal clone repositories with the user's credentials.
- **A separate arsenal for each configuration.** Rejected: the agent would see a search and a load
  tool from each, each adding its instructions and its reminder to every request, the model would
  choose where to search, and each would read the agent's own folders, repeating their items.

## Consequences

- A store declared in a project's configuration serves only the sessions of that project.
- A store declared in several configurations is read with no item repeated.
- Lists only add up: a project's configuration cannot take a store of the general configuration
  away.
- A team wanting its stores used in a project asks each member to declare them; a company rolls its
  stores out by writing the general configuration of each machine.
- A further arsenal installed under another name keeps working beside the first, with its own tools.
- arsenal fixes where the general configuration and the projects' configurations lie on each system.
