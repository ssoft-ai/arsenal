# Reminder

What prompts the agent to search the catalog before it acts, and what the person sees of it.

## Requirements

### REM-1. The agent searches for a new task

arsenal's plugin must add the reminder by a rule leading the agent to search the catalog for a
request bringing a new task as reliably as a reminder added to every request does.

- Need: N-5
- Origin: inferred from the owner's decision of 2026-12-09 that the reminder stays and reaches
  fewer requests; under Codex `open: R-3`
- Acceptance: Given arsenal's evaluation cases of requests bringing a new task, each run 3 times
  on the model skill-router's evaluations run the agent under test on, when they are run with a
  reminder on every request and with arsenal's rule, then every case in which a search follows in
  at least 2 runs of 3 with a reminder on every request does so with arsenal's rule.

### REM-2. No reminder on every request

arsenal's plugin must add the reminder only to the requests arsenal's rule selects, and not to every
request.

- Need: N-5
- Origin: owner, 2026-12-09; the rule `open: R-1`; under Codex `open: R-3`
- Acceptance: Given a session in which the first request starts a task and the agent searches for
  it, when a short answer continuing the task follows, then that answer reaches the model with no
  reminder.

### REM-3. Instructions at the start of a session

arsenal must tell the agent, in the instructions it gives at the start of a session, to search the
catalog for a task before acting on it.

- Need: N-5
- Origin: inferred from skill-router 0.4.0
- Acceptance: Given a new session, when arsenal's instructions are read, then they tell the agent to
  search before acting.

### REM-4. What the person sees

arsenal's plugin must show the person which items a search found and which were loaded, outside the
model's context.

- Need: N-2, N-11
- Origin: inferred from skill-router 0.4.0; under Codex `open: R-3`
- Acceptance: Given a session of Claude Code, when an item is found and loaded, then the console
  names the item, and the model's context carries no notice of it.

## Open research

### R-1. Which requests get the reminder

The reminder stays and reaches fewer requests than all of them. A measurement on the current
skill-router, on the model its evaluations run the agent under test on, compares the rules:

| Variant | The reminder goes to |
|---|---|
| every request | every request, as skill-router 0.4.0 does |
| start and longer requests | the first request of a context - a new session, after the command `/clear` or after compaction - and every request longer than a word count the measurement fixes |
| start only | the first request of a context |
| after a silence | a request after which the model has not searched for a number of requests the measurement fixes |

Each variant is measured by the share of requests bringing a new task that get a search, and by the
number of searches made for requests continuing a task. The variant chosen, among those other than
every request, meets the requirement REM-1 with the fewest searches for continuing requests; where
none meets that requirement, the owner decides. The measurement runs on the owner's word.
