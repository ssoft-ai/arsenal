# Catalog

The catalog holds every resource of every source a session sees; search finds resources in it and
load hands a resource to the agent. The copies of git stores are sources too.

## Resources

### CAT-1. Kinds

Arsenal must serve resources of the kinds skill, agent and command.

- Need: N-1
- Origin: [ADR-0003](../adr/0003-kinds-of-resources.md)
- Acceptance: Given a project holding a skill in the folder `.claude/skills`, an agent in the folder
  `.claude/agents` and a command in the folder `.claude/commands`, when a session of Claude Code
  starts there, then a search for each returns it with its kind.

### CAT-2. Kind and path on a load

Arsenal must name the kind and the path of the resource it loads.

- Need: N-1
- Origin: inferred from ADR-0003
- Acceptance: Given an agent in a plugin, when it is searched and then loaded, then the load names
  its kind and the path the search named.

### CAT-3. Layouts

Arsenal must read resources in the layouts of an Agent Skills folder, a Claude Code plugin, a Codex
plugin and a marketplace listing plugins, and must read a plugin a marketplace lists from another
repository as a store of its own, with that repository's access.

- Need: N-1
- Origin: [ADR-0004](../adr/0004-existing-layouts.md); the plugin listed from another repository
  inferred from N-6
- Acceptance: Given sources laid out as an Agent Skills folder, a Claude Code plugin, a Codex
  plugin and a marketplace listing a plugin from another repository, when a session starts, then
  the catalog holds the resources of each, the last from a copy of that other repository.

## Sources

### CAT-4. Project folders

Arsenal must read, under any agent, the project skill folders `.claude/skills`, `.codex/skills`,
`.agents/skills`, `.cursor/skills`, `.gemini/skills`, `.github/skills` and `.opencode/skills`, and
the project folders of agents and commands of every supported agent, in the launch folder, in every
folder above it up to the repository root, and in every folder below it but the folder
`node_modules` and folders whose names start with a dot, leaving out every folder inside an agent's
own home folder, such as the folder `~/.claude`. It must stop the walk below the launch folder after
200000 entries, answer the first search once the walk ends, and say in a search's answer that it
returns no project resource where the agent names no launch folder.

- Need: N-1, N-3, N-11
- Origin: inferred from skill-router 0.4.0; the folders of agents and commands inferred from
  ADR-0003; those of Codex `open: R-3`
- Acceptance: Given a skill `deploy` in the folder `.cursor/skills` of a subfolder of the launch
  folder and an agent `deploy` in the folder `.claude/agents` of the launch folder, when `deploy` is
  searched in a session of Codex naming the launch folder, then the answer returns each; given a
  session of Claude Code launched in the user's home folder, when a search runs, then each skill of
  the folder `~/.claude/skills` it returns carries the root tag `<user>` alone; given more than
  200000 entries below the launch folder, when the first search runs, then it answers once the walk
  has stopped; given a session of Codex naming no launch folder, when a search runs, then its answer
  says that it returns no project resource.

### CAT-5. The shared user folder

Arsenal must read the folder `~/.agents/skills` under any agent.

- Need: N-1, N-11
- Origin: inferred from skill-router 0.4.0
- Acceptance: Given a skill in the folder `~/.agents/skills`, when a session of Claude Code or of
  Codex starts, then the catalog holds the skill.

### CAT-6. The agent's own folders

Arsenal must read the folders of the agent it runs under - its managed or admin folder, its user
folders, the account's skills it keeps, its built-in skills, the folders added to the session and
the plugins it has enabled, as it loads them - under that agent alone. Under Codex it must take the
Codex home from the variable `CODEX_HOME`, or the folder `~/.codex` where it is unset, and offer no
tool, naming the Codex home it reads and the Codex home its plugin lies under on the standard error
stream, when these differ.

- Need: N-1, N-11
- Origin: inferred from skill-router 0.4.0; the folders of agents and commands under Codex
  `open: R-3`
- Acceptance: Given a skill in the folder `~/.codex/skills`, when a session of Claude Code starts,
  then the catalog does not hold the skill, and when a session of Codex starts, then it does; given
  the plugin installed under a Codex home other than the Codex home Arsenal takes, when a session of
  Codex starts, then Arsenal offers no tool and the standard error stream names each of those
  folders.

### CAT-7. Folders given at the start

Arsenal must read, in place of the folders the requirements CAT-4 to CAT-6 name, the folders given
to it at its start, and must offer no tool, naming the reason, when it starts outside an agent's
plugin with no folder given and no store declared.

- Need: N-3, N-11
- Origin: inferred from skill-router 0.4.0; the declared stores inferred from N-3
- Acceptance: Given an MCP client starting Arsenal with a folder, when a search runs, then it
  answers from that folder and from the declared stores alone; given no folder and no store, when
  the client starts Arsenal, then it lists no tool of Arsenal and the reason stands on the standard
  error stream.

### CAT-8. The order of sources

Arsenal must rank sources in the order its agent gives them - under Claude Code the managed folder,
the user folder, the account's skills, the folder `~/.agents/skills`, the project folders, the added
folders, the plugins - and the copies of stores after every source of the agent, those of the
general configuration first, then those of the project's configuration, and, within a configuration,
in the order of their declaration.

- Need: N-11
- Origin: inferred from skill-router 0.4.0; the place of the stores inferred from N-11, their order
  owner, 2026-12-09
- Acceptance: Given a skill `review` in the user folder of Claude Code and in a store's copy, when
  `review` is searched, then the user folder's comes first; given stores declared in a project's
  configuration and in the general configuration, each holding a skill `review`, when `review` is
  searched in that project, then the store of the general configuration comes first.

### CAT-9. Paths

Arsenal must name a resource by its path: a root tag for its source's root and the path from that
root, with `/` on every system, such as `<user>/commit-rules`, so that distinct resources have
distinct paths, and must name a folder or a plugin in a root tag by its path where the names of
folders or plugins repeat.

- Need: N-1
- Origin: inferred from skill-router 0.4.0
- Acceptance: Given the same skill under Windows and under Linux, when it is searched, then each
  answer names it by the same path; given folders of the same name added to the session, each
  holding a skill `review`, when `review` is searched, then the results name distinct paths.

### CAT-10. Reading the project again

Arsenal must read the folders below the launch folder again when the user asks for it through a
command of Arsenal's plugin, where a probe record shows that command working under the agent.

- Need: N-11
- Origin: inferred from skill-router 0.4.0, command `/skill-router:update-skill-routes`; under Codex
  `open: R-3`
- Acceptance: Given a skill added below the launch folder after a session of Claude Code started,
  when the user asks for the folders to be read again, then the next search returns the skill.

## Search

### CAT-11. Search by the words of a task

Arsenal must return the resources sharing words with a query grouped by name, best first, a word
matching its other forms, such as `commits` matching `commit`, and no article, preposition,
conjunction or pronoun counting as a shared word: as many names as the search asks for, 10 where it
asks for no number and at most 20, each with every resource of that name (CAT-14). Arsenal must rank
a resource whose name carries the query's words above a resource carrying them in its description
alone, and that above a resource carrying them in its text alone, and a name by its best resource.

- Need: N-1, N-2
- Origin: inferred from skill-router 0.4.0
- Acceptance: Given a skill named `commit-rules` and a skill naming commits only in its text, when
  `commit message` is searched, then `commit-rules` comes first; given the same skills, when
  `commits` is searched, then the answer names `commit-rules`; given a skill sharing no word with a
  query but the word `the`, when the query is searched, then the answer does not name the skill;
  given 11 resources of distinct names matching a query, when it is searched with no number asked
  for, then the answer names 10 names.

### CAT-12. Abbreviations

Arsenal must find a resource by an abbreviation of a table it keeps and by that abbreviation's full
form alike.

- Need: N-11
- Origin: inferred from skill-router 0.4.0, its table of abbreviations
- Acceptance: Given a skill whose description says `pull request` and the abbreviation `PR` in
  the table, when `PR` is searched, then the skill is returned.

### CAT-13. A result names its kind

Arsenal must name, for every resource a search returns, its kind, its path and its description.

- Need: N-1
- Origin: [ADR-0003](../adr/0003-kinds-of-resources.md); the path and the description inferred from
  skill-router 0.4.0
- Acceptance: Given a skill and an agent matching a query, when the query is searched, then each
  result names its kind, path and description.

### CAT-14. Resources sharing a name

Arsenal must return, with a resource a search returns, every resource of the same name, in the order
of their sources (CAT-8).

- Need: N-11
- Origin: inferred from skill-router 0.4.0
- Acceptance: Given a skill `review` in the project folder and in the user folder of Claude Code,
  when `review` is searched, then each is returned, the user folder's first.

## Load

### CAT-15. Loading a skill

Arsenal must answer a load of a skill with its instructions, its folder on disk and the skills
stored inside that folder.

- Need: N-1, N-11
- Origin: inferred from skill-router 0.4.0
- Acceptance: Given a skill whose folder holds the folder `references/` and a nested skill, when it
  is loaded, then the answer carries its instructions, the folder's path on the disk and the nested
  skill's path.

### CAT-16. Loading an agent

Arsenal must answer a load of an agent with its prompt and the tools and model its definition
names, for the model to hand them to a subagent.

- Need: N-1
- Origin: inferred from ADR-0003; whether a subagent can be started with them, under every
  supported agent, `open: R-3`
- Acceptance: Given an agent whose definition names tools and a model, when it is loaded, then the
  answer carries its prompt, its tools and its model.

### CAT-17. Loading a command

Arsenal must answer a load of a command with its text.

- Need: N-1
- Origin: inferred from ADR-0003
- Acceptance: Given a command in a plugin, when it is loaded, then the answer carries its text.

### CAT-18. What a load takes

Arsenal must load a resource named by its path (CAT-9), or by an end of a path no other resource
has.

- Need: N-11
- Origin: inferred from skill-router 0.4.0
- Acceptance: Given a resource alone in having a path ending in `review/checklist`, when
  `review/checklist` is loaded, then that resource is answered; given several such resources, when
  `review/checklist` is loaded, then the answer names each and loads none.

### CAT-19. Only resources of the catalog

Arsenal must refuse a load naming anything but a resource of the catalog.

- Need: N-1
- Origin: inferred from skill-router 0.4.0
- Acceptance: Given a path to a file outside every source, when it is loaded, then Arsenal refuses
  and hands over no content of the file.

### CAT-20. Nested skills

Arsenal must name, in the instructions it gives the agent at the start of a session, the skills
stored inside other skills' folders of every source known at that moment, as a tree of paths.

- Need: N-1, N-11
- Origin: inferred from skill-router 0.4.0
- Acceptance: Given a skill stored inside another skill's folder in the user folder, when a session
  starts, then the instructions name its path in the tree.

### CAT-21. The instructions' length

Arsenal must keep its instructions within a length its setting `ARSENAL_INSTRUCTIONS_LIMIT` gives,
cutting the tree from its deepest levels to fit, and keep the tree whole when the setting is
absent. Arsenal's plugin for Claude Code must set the setting to Claude Code's limit on an MCP
server's instructions, or to 4096 characters where that limit is unset.

- Need: N-2, N-11
- Origin: inferred from skill-router 0.4.0, its server and its file `.mcp.json`; the name and the
  mapping after C-2
- Acceptance: Given the setting at 1000 characters and a tree longer than that, when a session
  starts, then the instructions are at most 1000 characters long and hold the tree's upper levels;
  given a session of Claude Code with no limit of its own set, when it starts, then the instructions
  are at most 4096 characters long.

## Interface

### CAT-22. Search and load tools for every kind

Arsenal must offer search and load through tools whose input names no kind, so that adding a kind
changes the input of no tool. Arsenal's plugin for Claude Code must have the agent load these tools
into every session, never deferred.

- Need: N-2, N-11
- Origin: [ADR-0003](../adr/0003-kinds-of-resources.md); the loading into every session inferred
  from skill-router 0.4.0, its file `.mcp.json`
- Acceptance: Given the input schemas of the search and load tools, when they are read, then no
  field names a kind; given a session of Claude Code, when its first request is sent, then the
  tools stand among the session's tools with no tool search before them.

### CAT-23. The agent's skill listing

Arsenal's plugin for an agent that lists every skill's description in each session must offer an
option, on by default, listing the skills by name alone, unless the user's or the project's settings
already set the size of that listing; it must remove the setting it writes for that when the last
running session of the project ends, or, after a session ended without the plugin's hooks running,
when the next session of the project ends, and must leave the agent's own loading of a skill working
beside it.

- Need: N-2, N-11
- Origin: inferred from skill-router 0.4.0, option `skill_names_only`; whether Codex offers such a
  listing `open: R-3`
- Acceptance: Given the option on under Claude Code, and user and project settings holding no key
  `skillListingMaxDescChars` and no key `skillListingBudgetFraction`, when a session starts, then
  the session's skill listing shows no description of a skill Arsenal serves; given such a key in
  the user's settings, when a session starts, then the listing follows that setting; given the
  option on and no other session of the project running, when the session ends, then the project's
  settings hold none of the keys the plugin wrote; given the option on and a session of the project
  started after another, when the earlier ends while the later runs, then the project's settings
  still hold the key the plugin wrote; given the option on, when the user calls a skill by the
  agent's own `/` command, then the skill is loaded.

### CAT-24. The agent's agent listing

Arsenal's plugin for an agent that lists every agent's description in each request must offer an
option, off by default, keeping the agents of plugins out of that listing, while the built-in agents
stay in it, removing what it writes into the project's settings as the requirement CAT-23 removes
its setting, and keeping what the project's own settings hold.

- Need: N-2
- Origin: inferred from ADR-0002 and skill-router's open work on agents (its issue #43); the default
  off inferred from the question the research R-3 leaves open on a subagent's tools; under Codex
  `open: R-3`
- Acceptance: Given the option on under Claude Code, when a session starts, then the Agent tool
  lists no agent of a plugin and lists the built-in agents; given the option on, when a plugin is
  installed during a session, then the Agent tool stops listing its agents within that session;
  given the option off, when a session starts, then the Agent tool lists every installed agent;
  given a project whose own settings deny an agent and no other session of the project running, when
  the session ends, then that denial stays and the project's settings hold none of the keys the
  plugin wrote.

## Open research

### R-3. What the supported agents offer

No run has shown:

| Question | Settles |
|---|---|
| which folders hold agents and commands under Codex, of a project and of the user | CAT-4, CAT-6 |
| whether a subagent can be started with a prompt, tools and a model, under each supported agent; the Agent tool of Claude Code takes no list of tools | CAT-16, CAT-24 and forced invocation of an agent |
| whether Codex's listings of skills and of agents can be cut | CAT-23, CAT-24 |
| whether a plugin under Codex can add a text to a request and show a notice to the user | the reminder and the notices to the user |
| whether a plugin command and an MCP prompt reach the user under Codex | the channels of forced invocation, of reading the project again and of updating stores |

A probe under each supported agent answers each; a feature an agent cannot carry is decided
against the constraint C-1 by the owner.
