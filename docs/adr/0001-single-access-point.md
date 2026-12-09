# ADR-0001: arsenal is a single access point to the user's arsenal

## Context

An AI agent works with skills, agents and commands that lie in many places: the agent's own
folders, the project's folders, plugins, and repositories a team keeps for its people. The project
takes on several goals at once - serving every kind of item, serving items from team stores,
serving them by the user's access rights, calling an item on demand, reporting the arsenal's
state - and a purpose is needed to decide between them where they pull apart.

The router this project replaces, skill-router, is described by its saving of context: skills
listed by name alone and loaded on demand.

## Decision

arsenal gives an AI agent of any system a single access point to its user's arsenal - the skills,
agents and commands in the agent's folders, the project's folders and the team's stores: it finds
what a task needs, serves it by the user's rights, and shows what the arsenal holds, what it costs
and what state it is in. Saving context is a consequence of that purpose, not the purpose.

## Alternatives Considered

- **Saving context as the purpose.** Rejected: saving context follows from the single access point,
  since an item served through it enters the context only when the task needs it. A context-saving
  purpose gives no ground for team stores, access rights or forced invocation.

## Consequences

- A feature belongs to arsenal where it brings an item to the agent, or shows the arsenal's state,
  through the single access point; a feature serving none of these does not.
- Items the agent reaches outside arsenal, such as an agent's own skill listing, stay a cost the
  health report shows, as far as the agent's plugin can measure it, rather than a fault of arsenal.
- arsenal grows beyond search into stores, rights and a health report, so it carries more surface
  than a router: more to specify, test and keep working under every agent.
