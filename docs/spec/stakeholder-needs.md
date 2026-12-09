# Stakeholder needs

## Stakeholders

| ID | Stakeholder | Interest |
|---|---|---|
| S-1 | agent user | wants the items a task needs to reach the AI agent they work with |
| S-2 | store administrator | wants the team's or the company's items to reach the people granted access to its store |
| S-3 | item author | wants a skill, an agent or a command they wrote to reach a store's users |

The systems arsenal interacts with are the AI agents serving the stakeholder S-1, Claude Code and
Codex, and the git hostings keeping the stores.

## Needs

| ID | Stakeholder | Need | Source |
|---|---|---|---|
| N-1 | S-1 | every item of the arsenal - skill, agent or command - reaches the agent through a single access point, wherever the item lies | owner, 2026-12-08; [ADR-0001](../adr/0001-single-access-point.md) |
| N-2 | S-1 | an item takes the agent's context only when the task needs it | [ADR-0001](../adr/0001-single-access-point.md) |
| N-3 | S-1 | the items of the project's folders and of the stores are the same under every supported agent | owner, 2026-12-08; C-1 |
| N-4 | S-1 | a named item is called on demand, with no reliance on the model's search | owner, 2026-12-08 |
| N-5 | S-1 | the agent finds the items a task needs with no reminder added to every request | owner, 2026-12-08 and 2026-12-09 |
| N-6 | S-2 | the team's items reach the people and groups the hosting grants access to the store, and nobody it never granted access | owner, 2026-12-08 |
| N-7 | S-3 | an item enters a store through the store's usual review | owner, 2026-12-09 |
| N-8 | S-1 | the user sees what the arsenal holds, what it costs, what goes unused, the state of each store and what is broken | owner, 2026-12-08 |
| N-9 | S-1 | arsenal keeps serving when git or the network fails | owner, 2026-12-09 |
| N-10 | S-1 | arsenal takes no secret and no login of its own | owner, 2026-12-09 |
| N-11 | S-1 | arsenal replaces skill-router with nothing skill-router does lost | owner, 2026-12-09; [ADR-0002](../adr/0002-separate-project-from-an-empty-repository.md) |
| N-12 | S-1 | the user connects stores for all of their work, or for a project alone, and an administrator of a company's machines connects them as the user does | owner, 2026-12-09 |

## Constraints

| ID | Constraint | Source |
|---|---|---|
| C-1 | a feature ships only where it works under every supported agent | owner, 2026-11-30 |
| C-2 | the code finding and serving items reads no setting, variable or limit of a particular agent; such a value enters as a neutral setting of arsenal's own, `ARSENAL_*`, which the agent's plugin maps the agent's value onto; naming the folders where each agent keeps its items is the exception | owner, 2026-11-10 and 2026-11-30, for skill-router |
| C-3 | a text the model reads - server instructions, tool descriptions, a reminder - changes only together with an evaluation measuring it | owner, 2026-11-10, for skill-router |
| C-4 | the code is written anew; a part of skill-router enters only once verified against this specification | [ADR-0002](../adr/0002-separate-project-from-an-empty-repository.md) |
