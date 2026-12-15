# Health monitoring

What the arsenal holds, what it costs, the state of each store and what is broken
([ADR-0010](../adr/0010-health-monitoring-in-arsenal.md)).

## Requirements

### HLT-1. Monitoring reaches the user

Arsenal must show the user, under every supported agent, the arsenal's state the requirements HLT-2
to HLT-8 name; the way it reaches the user is chosen when monitoring is implemented.

- Need: N-8
- Origin: owner, 2026-12-09, that Arsenal monitors the arsenal's health
  ([ADR-0010](../adr/0010-health-monitoring-in-arsenal.md)); owner, 2026-12-15, that the way is
  chosen at implementation
- Acceptance: Given a session of Claude Code and a session of Codex, when the user takes the way
  monitoring offers, then the state the requirements HLT-2 to HLT-8 name is shown.

### HLT-2. What the arsenal holds

Monitoring must list every resource of the catalog by kind and by source, with the version of each
plugin.

- Need: N-8
- Origin: owner, 2026-12-08
- Acceptance: Given a plugin with skills, when monitoring shows the state, then it lists its
  resources under the plugin with the plugin's version.

### HLT-3. What Arsenal costs

Monitoring must state how many characters Arsenal itself adds to a request: its instructions and
tool descriptions, carried by every request, and the reminder, with the share of requests it was
added to.

- Need: N-2, N-8
- Origin: owner, 2026-12-08
- Acceptance: Given a session, when monitoring shows the state, then it states the characters of the
  instructions, of the tool descriptions and of the reminder, each equal to the length of the text
  Arsenal sends, and the share of the session's requests the reminder reached.

### HLT-4. What the agent's own mechanisms cost

Arsenal's plugin for an agent must add to monitoring how many characters each of the agent's own
mechanisms the research R-4 finds measurable adds to every request - under Claude Code, each
plugin's hooks, each MCP server's instructions and the agent's own listing of skills and agents, by
the plugin each listed resource comes from.

- Need: N-2, N-8
- Origin: [ADR-0010](../adr/0010-health-monitoring-in-arsenal.md); how a plugin measures them
  `open: R-4`
- Acceptance: Given a Claude Code session with a plugin whose hook adds text to every request, and a
  hook's text the research R-4 finds measurable, when monitoring shows the state, then it names the
  plugin and the characters its hook adds.

### HLT-6. The state of each store

Monitoring must state, for each store, declared or listed by a store's marketplace, whether its last
update reached the store, with git's reason where it did not, when its copy was last updated, and
the tag or commit the copy stands at.

- Need: N-6, N-8
- Origin: owner, 2026-12-08
- Acceptance: Given a store whose last update failed for want of network, when monitoring shows the
  state, then it states that the update did not reach the store with git's reason, the time of the
  last successful update and the commit the copy stands at.

### HLT-7. What is broken

Monitoring must name every resource whose description cannot be read, and every store that cannot be
copied or updated with the reason git gave, adding, where the hosting is GitHub or GitLab and git
fails for want of a login or with a login the hosting rejects, the command that logs in to it.

- Need: N-8, N-10
- Origin: owner, 2026-12-08, that monitoring shows what is broken; the cases inferred from N-8 and
  [ADR-0009](../adr/0009-credentials-from-the-users-git.md)
- Acceptance: Given a skill with malformed frontmatter and a private store declared in the general
  configuration on GitHub the user's git has no login for, when monitoring shows the state, then it
  names the skill, and names the store with git's reason and the command `gh auth login`.

### HLT-8. Names several resources share

Monitoring must name every name several resources share, with the paths of those resources in the
order of their sources, apart from what is broken.

- Need: N-8
- Origin: inferred from CAT-14
- Acceptance: Given a skill `review` in the user folder and in a store's copy, when monitoring shows
  the state, then it names `review` with each path, the user folder's first, outside the list of
  what is broken.

### HLT-9. Monitoring changes nothing

Monitoring must change no resource, no source, no store and no setting.

- Need: N-8
- Origin: owner, 2026-12-08
- Acceptance: Given the sources and stores of a session, when monitoring shows the state, then every
  file of them stands as before.

## Open research

### R-4. What a plugin can measure

No run has shown which records let an agent's plugin measure what that agent's other plugins and MCP
servers add to every request - the session's transcript, the agent's settings and state files, or a
request seen by a hook. A probe under each supported agent answers it, and settles the requirement
HLT-4.
