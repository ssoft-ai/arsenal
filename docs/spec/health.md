# Health report

What the arsenal holds, what it costs, what goes unused, the state of each store and what is broken
([ADR-0010](../adr/0010-health-report-in-arsenal.md)).

## Requirements

### HLT-1. The report on request

arsenal must give the health report when the person asks for it, through a plugin command of the
kind the requirement INV-1 names and an MCP prompt of the kind the requirement INV-2 names, each
where the probe the requirement INV-5 names shows it working under the agent.

- Need: N-8
- Origin: [ADR-0010](../adr/0010-health-report-in-arsenal.md); the channels inferred from ADR-0006;
  a notice at the start of a session `open: R-5`; under Codex `open: R-3`
- Acceptance: Given a session of Claude Code, when the person asks for the report, then it is given,
  and no request before the asking carries it.

### HLT-2. What the arsenal holds

The report must list every item of the catalog by kind and by source, with the version of each
plugin.

- Need: N-8
- Origin: owner, 2026-12-08
- Acceptance: Given a plugin with skills, when the report is given, then it lists its items under
  the plugin with the plugin's version.

### HLT-3. What arsenal costs

The report must state how many characters arsenal itself adds to a request: its instructions and
tool descriptions, carried by every request, and the reminder, with the share of requests it was
added to.

- Need: N-2, N-8
- Origin: owner, 2026-12-08
- Acceptance: Given a session, when the report is given, then it states the characters of the
  instructions, of the tool descriptions and of the reminder, each equal to the length of the text
  arsenal sends, and the share of the session's requests the reminder reached.

### HLT-4. What the agent's own mechanisms cost

arsenal's plugin for an agent must add to the report how many characters each of the agent's own
mechanisms the research R-4 finds measurable adds to every request - under Claude Code, each
plugin's hooks, each MCP server's instructions and the agent's own listing of skills and agents, by
the plugin each listed item comes from.

- Need: N-2, N-8
- Origin: [ADR-0010](../adr/0010-health-report-in-arsenal.md); how a plugin measures them
  `open: R-4`
- Acceptance: Given a Claude Code session with a plugin whose hook adds text to every request, and a
  hook's text the research R-4 finds measurable, when the report is given, then it names the plugin
  and the characters its hook adds.

### HLT-5. What goes unused

The report must name the items not loaded, and the plugins none of whose items was loaded, through
arsenal within the period the request for the report gives, or 60 days where it gives none, with the
days since each was last loaded or that it was never loaded, leaving out an item arsenal first saw
within that period, and must say that loads made by the agent's own mechanisms are not counted.
arsenal's plugin for an agent whose record of plugin use the research R-4 finds readable must leave
out of that list a plugin the record shows used within the period.

- Need: N-8
- Origin: owner, 2026-12-08; the period, its default and the agent's record of plugin use inferred
  from the planned work of the project plugin-audit (ADR-0010); what a plugin can read of that
  record `open: R-4`
- Acceptance: Given a skill loaded yesterday, a plugin none of whose items was loaded for 90 days
  and a skill added 7 days ago, when the report is asked for with no period, then it names the
  plugin with its days since the last load, does not name the skill loaded yesterday or the skill
  added 7 days ago, and states that the agent's own loads are not counted; given the same items,
  when the report is asked for with a period of 120 days, then it does not name the plugin.

### HLT-6. The state of each store

The report must state, for each store, declared or listed by a store's marketplace, whether its last
update reached the store, with git's reason where it did not, when its copy was last updated, and
the tag or commit the copy stands at.

- Need: N-6, N-8
- Origin: owner, 2026-12-08
- Acceptance: Given a store whose last update failed for want of network, when the report is given,
  then it states that the update did not reach the store with git's reason, the time of the last
  successful update and the commit the copy stands at.

### HLT-7. What is broken

The report must name every item whose description cannot be read, and every store that cannot be
copied or updated with the reason git gave, adding, where the hosting is GitHub or GitLab and git
fails for want of a login or with a login the hosting rejects, the command that logs in to it.

- Need: N-8, N-10
- Origin: owner, 2026-12-08, that the report shows what is broken; the cases inferred from N-8 and
  [ADR-0009](../adr/0009-credentials-from-the-users-git.md)
- Acceptance: Given a skill with malformed frontmatter and a private store declared in the general
  configuration on GitHub the user's git has no login for, when the report is given, then it names
  the skill, and names the store with git's reason and the command `gh auth login`.

### HLT-8. Names several items share

The report must name every name several items share, with the paths of those items in the order of
their sources, apart from what is broken.

- Need: N-8
- Origin: inferred from CAT-14
- Acceptance: Given a skill `review` in the user folder and in a store's copy, when the report is
  given, then it names `review` with each path, the user folder's first, outside the list of what
  is broken.

### HLT-9. The report changes nothing

The report must change no item, no source, no store and no setting.

- Need: N-8
- Origin: owner, 2026-12-08
- Acceptance: Given the sources and stores of a session, when the report is given, then every file
  of them stands as before.

## Open research

### R-4. What a plugin can measure

No run has shown which records let an agent's plugin measure what that agent's other plugins and MCP
servers add to every request, and when the agent last used each plugin - the session's transcript,
the agent's settings and state files, or a request seen by a hook. A probe under each supported
agent answers it, and settles the requirements HLT-4 and HLT-5.

### R-5. The notices of the project plugin-audit

The project plugin-audit planned a notice at the start of a session naming a newly enabled plugin,
against a list of plugins the user approved, and a periodic check at the start of a session naming
the plugins gone unused. Whether they carry over into arsenal is the owner's decision; until it is
taken, the report is given on request alone.
