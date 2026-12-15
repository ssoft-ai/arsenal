# Arsenal requirements

## Purpose

Arsenal gives an AI agent of any system a single access point to its user's arsenal - the skills,
agents and commands in the agent's folders, the project's folders and the git stores the user has
access to: it finds what a task needs, serves it, and shows what the arsenal holds, what it costs
and what state it is in ([ADR-0001](../adr/0001-single-access-point.md)).

## Scope

In scope:

- skills, agents and commands;
- the folders of the agents and of the project, plugins, git stores, and folders given to Arsenal
  at its start;
- search, load, forced invocation, the reminder to search, health monitoring;
- Claude Code and Codex as supported agents, and any other MCP client through the folders given
  at its start and the declared stores.

Out of scope:

| Left out | Where it stands |
|---|---|
| tools of MCP servers served through Arsenal | later |
| agents other than Claude Code and Codex as supported agents | later |
| hooks, output styles and agent settings | later, when git stores are in use |
| a variant of a skill or a command written for a model, served to the model loading it | later |
| adding or changing the resources of a store | `git push` or a pull request to the store's repository: Arsenal only reads stores |

## Glossary

| Term | Meaning |
|---|---|
| resource | a skill, an agent or a command Arsenal serves; a resource of the MCP protocol is named an MCP resource |
| agent | the AI agent a session runs, such as Claude Code or Codex; where the resource kind agent meets it, the resource is named by its kind |
| supported agent | Claude Code or Codex, the agents Arsenal ships a plugin for |
| the arsenal | every resource a user has, in the catalog or reached by the agent's own mechanisms |
| project | the repository holding the launch folder, or the launch folder outside a repository |
| launch folder | the folder a session of the agent starts in; Codex names it to Arsenal in a tool call, and may name none |
| user | the human an agent works for |
| kind | what a resource is: skill, agent or command |
| source | a place resources come from: a folder of an agent or of a project, a plugin, a copy of a store, a folder given to Arsenal at its start |
| root tag | the label naming a source's root in a resource's path, such as `<user>` |
| path | a resource's root tag and the path from that root to the resource, with `/` on every system |
| store | a git repository holding resources, on any hosting, available to the users whose git reaches it |
| copy | a clone of a store on the user's disk, which Arsenal reads |
| general configuration | Arsenal's file where the user declares the stores read in every session |
| project's configuration | Arsenal's file, kept outside the project's repository, where the user declares the stores read only in the sessions of that project |
| catalog | every resource of every source a session sees |
| search | finding the resources whose name, description or text share words with a task |
| load | handing a resource to the agent, with what its kind carries |
| reminder | a text Arsenal's plugin adds to a request, prompting the agent to search the catalog |
| forced invocation | the user calling a resource by its name, with no search by the model |
| channel | a way a user reaches an action of Arsenal, such as a command of a plugin or an MCP prompt |
| probe record | a file in Arsenal's repository recording a run that shows a mechanism of an agent working or not |
| health monitoring | showing the user what the arsenal holds, what it costs, the state of each store and what is broken |

## Files

| File | Holds |
|---|---|
| [stakeholder-needs.md](stakeholder-needs.md) | the stakeholders, their needs and the constraints on the solution |
| [catalog.md](catalog.md) | resources and their kinds, the sources read, search and load |
| [reminder.md](reminder.md) | what prompts the agent to search, and what the user sees of it |
| [invocation.md](invocation.md) | calling a named resource on demand |
| [stores.md](stores.md) | git stores, their copies and access |
| [health.md](health.md) | what the arsenal holds and costs, the state of stores, what is broken |

## Requirements

A requirement has an identifier made of its file's prefix and a number, and a block of this form,
whose subject is Arsenal, Arsenal's plugin for an agent, or health monitoring:

```markdown
### <PREFIX>-<n>. <title>

<subject> must <behaviour>.

- Need: <N-n>, ...
- Origin: <origin>
- Acceptance: Given <state>, when <action>, then <observable outcome>.
```

| Origin | Meaning |
|---|---|
| an ADR, an owner decision with its date, or a constraint `C-n` | decided by the owner of Arsenal |
| `inferred from <source>` | derived from the source named, such as skill-router 0.4.0; agreed with the owner when the pull request adding it is reviewed |
| `open: <research>` | the behaviour waits for the research named under Open research; a requirement whose whole origin is open carries no Acceptance line until the research ends, and a requirement partly open carries it for its decided part |

An origin may join several of these, each for the part of the requirement it covers.

## Open research

| ID | Question | Settles | Where |
|---|---|---|---|
| R-1 | how the agent comes to search the catalog for a new task | REM-1, REM-2 | [reminder.md](reminder.md) |
| R-3 | what Codex offers for agents, commands and plugin mechanisms, and what a subagent of each supported agent can take | CAT-4, CAT-6, CAT-10, CAT-16, CAT-23, CAT-24, REM-1, REM-2, REM-4, INV-1, INV-3, INV-5, INV-6, STO-9, STO-10 | [catalog.md](catalog.md) |
| R-4 | what a plugin can measure of its agent's own mechanisms | HLT-4 | [health.md](health.md) |
