# Reminder

What prompts the agent to search the catalog before it acts, and what the user sees of it.

## Requirements

### REM-1. The agent searches for a new task

Arsenal must lead the agent to search the catalog for a request bringing a new task as reliably as
skill-router 0.4.0 does with its reminder on every request.

- Need: N-5, N-11
- Origin: inferred from N-5 and N-11; the way `open: R-1`; under Codex `open: R-3`
- Acceptance: Given Arsenal's evaluation cases of requests bringing a new task, each run 3 times
  on each model the owner names for the measurement, when they are run under skill-router 0.4.0
  and under Arsenal, then every case in which a search follows in at least 2 runs of 3 under
  skill-router does so under Arsenal.

### REM-2. No reminder on every request

Arsenal's plugin must add no reminder to every request.

- Need: N-5
- Origin: owner, 2026-12-08; the way `open: R-1`; under Codex `open: R-3`
- Acceptance: Given a session in which the first request starts a task and the agent searches for
  it, when a short answer continuing the task follows, then that answer reaches the model with no
  text added by Arsenal's plugin.

### REM-3. Instructions at the start of a session

Arsenal must tell the agent, in the instructions it gives at the start of a session, to search the
catalog for a task before acting on it.

- Need: N-5
- Origin: inferred from skill-router 0.4.0
- Acceptance: Given a new session, when Arsenal's instructions are read, then they tell the agent to
  search before acting.

### REM-4. What the user sees

Arsenal's plugin must show the user which resources a search found and which were loaded, outside
the model's context.

- Need: N-2, N-11
- Origin: inferred from skill-router 0.4.0; under Codex `open: R-3`
- Acceptance: Given a session of Claude Code, when a resource is found and loaded, then the console
  names the resource, and the model's context carries no notice of it.

## Open research

### R-1. How the agent comes to search

The model decides on each turn, from the whole of its context, whether to call a tool; nothing in
the protocol forces a call. The research establishes, for each supported agent and for the
models the user runs:

- what of Arsenal reaches the model's context, and when: the tools' names, descriptions and input
  schemas, the server's instructions, and whether the agent defers the tools' definitions until the
  model loads them, as the tool search of Claude Code does;
- what else in the context draws the model away from the search: the agent's own listing of skills
  and agents, and the user's instructions;
- which of these, and which text a hook adds and where, change how often the model searches for a
  request bringing a new task and for a request continuing a task.

A measurement then compares the ways found, with a reminder on every request, as skill-router 0.4.0
adds it, as the reference: by the share of requests bringing a new task that get a search, and by
the number of searches made for requests continuing a task. The way chosen meets the requirements
REM-1 and REM-2 with the fewest searches for continuing requests; where none meets them, the owner
decides. The measurement runs on the owner's word, on the models the owner names for it, and the
run's record names those models.
