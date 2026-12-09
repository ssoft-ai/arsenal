# arsenal specification

## Purpose

arsenal gives an AI agent of any system a single access point to its user's arsenal - the skills,
agents and commands in the agent's folders, the project's folders and the team's stores: it finds
what a task needs, serves it by the user's rights, and shows what the arsenal holds, what it costs
and what state it is in ([ADR-0001](../adr/0001-single-access-point.md)).

## Scope

In scope:

- skills, agents and commands;
- the folders of the agents and of the project, plugins, team stores, and folders given to arsenal
  at its start;
- search, load, forced invocation, the reminder to search, the health report;
- Claude Code and Codex as supported agents, and any other MCP client through the folders given
  at its start and the declared stores.

Out of scope:

| Left out | Where it stands |
|---|---|
| tools of MCP servers served through arsenal | later |
| a store server of arsenal's own, with rights per item | later, behind the interface stores are read through |
| agents other than Claude Code and Codex as supported agents | later |
| hooks, output styles and agent settings | not in the first version |
| writing to a store | the store's own git review |
| Skills over MCP as a channel of forced invocation and as a kind of store | later, once Claude Code serves it with no question to the person on every load |
| the reports a model makes of the items it used | the user's own instructions to the agent |

## Glossary

| Term | Meaning |
|---|---|
| item | a skill, an agent or a command arsenal serves |
| agent | the AI agent a session runs, such as Claude Code or Codex; where the item kind agent meets it, the item is named by its kind |
| supported agent | Claude Code or Codex, the agents arsenal ships a plugin for |
| the arsenal | every item a user has, in the catalog or reached by the agent's own mechanisms |
| project | the repository holding the launch folder, or the launch folder outside a repository |
| launch folder | the folder a session of the agent starts in; Codex names it to arsenal in a tool call, and may name none |
| user, person | the human an agent works for; "person" names them where they act in a session |
| kind | what an item is: skill, agent or command |
| source | a place items come from: a folder of an agent or of a project, a plugin, a copy of a store, a folder given to arsenal at its start |
| root tag | the label naming a source's root in an item's path, such as `<user>` |
| path | an item's root tag and the path from that root to the item, with `/` on every system |
| store | a git repository holding items for a team or a company, on any hosting, whose access the hosting grants |
| copy | a clone of a store on the user's disk, which arsenal reads |
| general configuration | arsenal's file where the user declares the stores read in every session |
| project's configuration | arsenal's file, kept outside the project's repository, where the user declares the stores read only in the sessions of that project |
| catalog | every item of every source a session sees |
| search | finding the items whose name, description or text share words with a task |
| load | handing an item to the agent, with what its kind carries |
| reminder | a text arsenal's plugin adds to a request, prompting the agent to search the catalog |
| forced invocation | the person calling an item by its name, with no search by the model |
| channel | a way a person reaches an action of arsenal, such as a command of a plugin or an MCP prompt |
| probe record | a file in arsenal's repository recording a run that shows a mechanism of an agent working or not |
| health report | what the arsenal holds, what it costs, what goes unused, the state of each store and what is broken |

## Files

| File | Holds |
|---|---|
| [stakeholder-needs.md](stakeholder-needs.md) | the stakeholders, their needs and the constraints on the solution |
| [catalog.md](catalog.md) | items and their kinds, the sources read, search and load |
| [reminder.md](reminder.md) | what prompts the agent to search, and what the person sees of it |
| [invocation.md](invocation.md) | calling a named item on demand |
| [stores.md](stores.md) | team git stores, their copies and access |
| [health.md](health.md) | what the arsenal holds, costs and leaves unused, the state of stores, what is broken |

## Requirements

A requirement has an identifier made of its file's prefix and a number, and a block of this form,
whose subject is arsenal, arsenal's plugin for an agent, or the health report:

```markdown
### <PREFIX>-<n>. <title>

<subject> must <behaviour>.

- Need: <N-n>, ...
- Origin: <origin>
- Acceptance: Given <state>, when <action>, then <observable outcome>.
```

| Origin | Meaning |
|---|---|
| an ADR, an owner decision with its date, or a constraint `C-n` | decided by the owner of arsenal |
| `inferred from <source>` | derived from the source named, such as skill-router 0.4.0; agreed with the owner when the pull request adding it is reviewed |
| `open: <research>` | the behaviour waits for the research named under Open research; a requirement whose whole origin is open carries no Acceptance line until the research ends, and a requirement partly open carries it for its decided part |

An origin may join several of these, each for the part of the requirement it covers.

## Open research

| ID | Question | Settles | Where |
|---|---|---|---|
| R-1 | which requests get the reminder to search | REM-2 | [reminder.md](reminder.md) |
| R-2 | what happens to a store's copy when the hosting refuses access | STO-10, STO-12 | [stores.md](stores.md) |
| R-3 | what Codex offers for agents, commands and plugin mechanisms, and what a subagent of each supported agent can take | CAT-4, CAT-6, CAT-10, CAT-16, CAT-23, CAT-24, REM-1, REM-2, REM-4, INV-1, INV-3, INV-5, STO-9, STO-10, HLT-1 | [catalog.md](catalog.md) |
| R-4 | what a plugin can measure of its agent's own mechanisms | HLT-4, HLT-5 | [health.md](health.md) |
| R-5 | whether the session-start notice of a newly enabled plugin and the periodic check of unused plugins, planned by the project plugin-audit, carry over, an owner decision | HLT-1 | [health.md](health.md) |
