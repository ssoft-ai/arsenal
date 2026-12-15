# Forced invocation

The user calling a resource of the catalog by its name, with no search by the model
([ADR-0006](../adr/0006-forced-invocation-channels.md)).

## Requirements

### INV-1. A command of the plugin

Arsenal's plugin for each supported agent must offer, where the probe the requirement INV-5 names
shows it working, the command `/arsenal:use <name> [task]`, which puts the resource named by its
name or its path into the context together with the task.

- Need: N-4
- Origin: [ADR-0006](../adr/0006-forced-invocation-channels.md); under Codex `open: R-3`
- Acceptance: Given a skill `review` in a store's copy, when the user runs
  `/arsenal:use review the last commit` under Claude Code, then the context carries the skill's
  instructions, its folder and the task `the last commit`.

### INV-2. An MCP prompt

Arsenal must offer every MCP client listing prompts an MCP prompt taking a resource's name and a
task, which puts the named resource into the context together with the task.

- Need: N-3, N-4
- Origin: [ADR-0006](../adr/0006-forced-invocation-channels.md)
- Acceptance: Given an MCP client listing prompts, when it lists Arsenal's prompts, then a prompt
  with the arguments name and task is among them, and getting it answers with the resource and the
  task.

### INV-3. What each kind puts into the context

Arsenal must put into the context, for a forced invocation, what a load of the resource hands over,
with every placeholder of arguments the agent's own invocation replaces - under Claude Code the
placeholders `$ARGUMENTS`, `$ARGUMENTS[N]` and `$N` - replaced from the task, or by nothing where no
task is given, and, for a skill under Claude Code, the variable `${CLAUDE_SKILL_DIR}` replaced by
the skill's folder; for an agent, also the instruction to hand the task to a subagent running with
the agent's prompt, tools and model.

- Need: N-4
- Origin: inferred from ADR-0003; the replacement of the placeholders inferred from the agents' own
  invocation of skills and commands; what a subagent can take, under every supported agent,
  `open: R-3`
- Acceptance: Given an agent `planner`, when the user runs
  `/arsenal:use planner draft the release` under Claude Code, then the context carries the agent's
  prompt, tools and model and the instruction to hand `draft the release` to a subagent; given a
  command `fix` whose text holds `$ARGUMENTS`, when the user runs `/arsenal:use fix the build`
  under Claude Code, then the context carries the command's text with `the build` in place of the
  placeholder `$ARGUMENTS`; given a command `fix` whose text holds the placeholder `$1`, when the
  user runs `/arsenal:use fix build` under Claude Code, then the context carries the command's
  text with `build` in place of the placeholder; given a skill `deploy` whose text holds the
  variable `${CLAUDE_SKILL_DIR}`, when the user runs `/arsenal:use deploy` under Claude Code, then
  the context carries the skill's text with the skill's folder in place of the variable.

### INV-4. A name matching no resource, or several

Arsenal must answer a forced invocation whose name matches no resource, or several, by naming the
resources a search for the name returns, and put none of them into the context.

- Need: N-4
- Origin: inferred from N-4
- Acceptance: Given skills `review` in the project folder and in a store's copy, when the user
  runs `/arsenal:use review` under Claude Code, then the answer names each path and the context
  carries no skill; given no resource named `revew`, when the user runs `/arsenal:use revew` under
  Claude Code, then the answer names the resources a search for `revew` returns and the context
  carries none of them.

### INV-5. Under every supported agent

Arsenal must name, for each supported agent, the channels of forced invocation a recorded probe
shows working under that agent; its plugin for an agent must offer no command of forced invocation
the probe does not show working there, and Arsenal must have, under every supported agent, a channel
so named.

- Need: N-3, N-4
- Origin: [ADR-0006](../adr/0006-forced-invocation-channels.md); the constraint C-1; which channel
  Codex has `open: R-3`
- Acceptance: Given a release of Arsenal and the probe records kept in its repository, when the
  records and the plugins for Claude Code and Codex are read, then each supported agent has a
  channel its probe record shows working, and no plugin offers a command its probe record does not
  show working.

### INV-6. Commands a resource's text embeds

Arsenal must ask the user, before running a shell command a resource's text embeds for the agent to
run when the text is invoked - under Claude Code a line such as ``!`git status` `` - naming the
command and the resource, run it only where the user consents, and otherwise put the line into the
context as written. The user may have the answer remembered for that resource; a remembered answer
stops holding when the resource's text changes.

- Need: N-4, N-6
- Origin: owner, 2026-12-14, that the user is asked and the answer may be remembered; that a
  remembered answer lapses with a change of the text inferred from N-6, since an update of a store
  can change the text; the way of asking under Claude Code settled by the probe the requirement
  INV-5 names; under Codex `open: R-3`
- Acceptance: Given a command `status` in a store's copy whose text holds the line
  ``!`git status` ``, when the user runs `/arsenal:use status` under Claude Code, then the user is
  asked, with `git status` and the command's path named, before anything runs; when the user
  refuses, then `git status` does not run and the context carries the line as written; when the
  user consents and has the answer remembered, then the next `/arsenal:use status` runs
  `git status` with no question; when an update of the store changes the command's text, then the
  next `/arsenal:use status` asks again.
