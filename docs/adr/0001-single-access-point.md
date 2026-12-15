# ADR-0001: Arsenal is a single access point to the user's arsenal

## Context

An AI agent works with skills, agents and commands that lie in many places: the agent's own folders,
the project's folders, plugins, and git repositories keeping resources for the user. The project
takes on several goals at once - serving every kind of resource, serving resources from git stores,
calling a resource on demand, monitoring the arsenal's state - and a purpose is needed to decide
between them where they pull apart.

The router this project replaces, skill-router, is described by its saving of context: skills
listed by name alone and loaded on demand.

## Decision

Arsenal gives an AI agent of any system a single access point to its user's arsenal - the skills,
agents and commands in the agent's folders, the project's folders and the git stores the user has
access to: it finds what a task needs, serves it, and shows what the arsenal holds, what it costs
and what state it is in. Saving context is a consequence of that purpose, not the purpose.

## Alternatives Considered

- **Saving context as the purpose.** Rejected: saving context follows from the single access point,
  since a resource served through it enters the context only when the task needs it. A
  context-saving purpose gives no ground for git stores or forced invocation.

## Consequences

- A feature belongs to Arsenal where it brings a resource to the agent, or shows the arsenal's
  state, through the single access point; a feature serving none of these does not.
- Resources the agent reaches outside Arsenal, such as an agent's own skill listing, stay a cost the
  health monitoring shows, as far as the agent's plugin can measure it, rather than a fault of
  Arsenal.
- Arsenal grows beyond search into stores and health monitoring, so it carries more surface
  than a router: more to specify, test and keep working under every agent.
