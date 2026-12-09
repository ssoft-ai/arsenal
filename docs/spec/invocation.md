# Forced invocation

The person calling an item of the catalog by its name, with no search by the model
([ADR-0006](../adr/0006-forced-invocation-channels.md)).

## Requirements

### INV-1. A command of the plugin

arsenal's plugin for each supported agent must offer, where the probe the requirement INV-5 names
shows it working, the command `/arsenal:use <name> [task]`, which puts the item named by its name
or its path into the context together with the task.

- Need: N-4
- Origin: [ADR-0006](../adr/0006-forced-invocation-channels.md); under Codex `open: R-3`
- Acceptance: Given a skill `review` in a store's copy, when the person runs
  `/arsenal:use review the last commit` under Claude Code, then the context carries the skill's
  instructions, its folder and the task `the last commit`.

### INV-2. An MCP prompt

arsenal must offer every MCP client listing prompts an MCP prompt taking an item's name and a task,
which puts the named item into the context together with the task.

- Need: N-3, N-4
- Origin: [ADR-0006](../adr/0006-forced-invocation-channels.md)
- Acceptance: Given an MCP client listing prompts, when it lists arsenal's prompts, then a prompt
  with the arguments name and task is among them, and getting it answers with the item and the
  task.

### INV-3. What each kind puts into the context

arsenal must put into the context, for a forced invocation, what a load of the item hands over, with
every placeholder of arguments the agent's own invocation replaces - under Claude Code the
placeholders `$ARGUMENTS`, `$ARGUMENTS[N]` and `$N` - replaced from the task, or by nothing where no
task is given, and, for a skill under Claude Code, the variable `${CLAUDE_SKILL_DIR}` replaced by
the skill's folder; for an agent, also the instruction to hand the task to a subagent running with
the agent's prompt, tools and model.

- Need: N-4
- Origin: inferred from ADR-0003; the replacement of the placeholders inferred from the agents' own
  invocation of skills and commands; what a subagent can take, under every supported agent,
  `open: R-3`
- Acceptance: Given an agent `planner`, when the person runs
  `/arsenal:use planner draft the release` under Claude Code, then the context carries the agent's
  prompt, tools and model and the instruction to hand `draft the release` to a subagent; given a
  command `fix` whose text holds `$ARGUMENTS`, when the person runs `/arsenal:use fix the build`
  under Claude Code, then the context carries the command's text with `the build` in place of the
  placeholder `$ARGUMENTS`; given a command `fix` whose text holds the placeholder `$1`, when the
  person runs `/arsenal:use fix build` under Claude Code, then the context carries the command's
  text with `build` in place of the placeholder; given a skill `deploy` whose text holds the
  variable `${CLAUDE_SKILL_DIR}`, when the person runs `/arsenal:use deploy` under Claude Code, then
  the context carries the skill's text with the skill's folder in place of the variable.

### INV-4. A name matching no item, or several

arsenal must answer a forced invocation whose name matches no item, or several, by naming the items
a search for the name returns, and put none of them into the context.

- Need: N-4
- Origin: inferred from N-4
- Acceptance: Given skills `review` in the project folder and in a store's copy, when the person
  runs `/arsenal:use review` under Claude Code, then the answer names each path and the context
  carries no skill; given no item named `revew`, when the person runs `/arsenal:use revew` under
  Claude Code, then the answer names the items a search for `revew` returns and the context
  carries none of them.

### INV-5. Under every supported agent

arsenal must name, for each supported agent, the channels of forced invocation a recorded probe
shows working under that agent; its plugin for an agent must offer no command of forced invocation
the probe does not show working there, and arsenal must have, under every supported agent, a channel
so named.

- Need: N-3, N-4
- Origin: [ADR-0006](../adr/0006-forced-invocation-channels.md); the constraint C-1; which channel
  Codex has `open: R-3`
- Acceptance: Given a release of arsenal and the probe records kept in its repository, when the
  records and the plugins for Claude Code and Codex are read, then each supported agent has a
  channel its probe record shows working, and no plugin offers a command its probe record does not
  show working.
