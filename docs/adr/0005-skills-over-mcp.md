# ADR-0005: Arsenal keeps its own search and load beside Skills over MCP

## Context

The MCP extension `io.modelcontextprotocol/skills`, specified by SEP-2640, lets a server serve
skills an MCP client lists and loads by itself. It serves skills alone, in the Agent Skills format,
and has no counterpart for agents or commands. A probe on Claude Code 2.1.332, on 2026-11-28, served
skills from a stub MCP server, added by a plugin and at user scope, in interactive sessions and
under the command `claude -p`, and found:

| Property | Found |
|---|---|
| sessions declaring the extension | interactive ones only; under the command `claude -p` it is not declared and the skills are not listed |
| a load from a plugin's server | in the default permission mode, a dialog on every load of a version not yet approved, with the choices "Allow once", "Allow this version" and "Deny"; the permission rules in the settings are ignored for such a server |
| a load from a server added at user scope | silent once the permission rule `Skill(mcp__<server>__*)` stands in the user's settings |
| a skill's files | no folder on disk: the model reads the folder `references/` as MCP resources, and scripts get only a `skill://` address |
| arguments | the variable `$ARGUMENTS` substituted, the variable `${CLAUDE_SKILL_DIR}` not |
| an organization account | the extension off until the organization's owner enables it |

Arsenal serves skills, agents and commands through its own search and load, and hands over a
skill's folder on disk (ADR-0003).

## Decision

Arsenal does not replace Skills over MCP, and is not replaced by it: the extension serves skills
alone, while Arsenal serves agents and commands as well. Search and load stay Arsenal's main path.
The extension is a candidate further channel for the forced invocation of skills and a candidate
kind of store holding skills - remote skill servers behind the interface stores are read through -
each revisited once Claude Code honours the permission rules for a plugin's server, or lets a plugin
declare trust in its skills, or serves MCP skills under the command `claude -p`.

## Alternatives Considered

- **Serve skills through the extension under the plugin.** Rejected: the user is asked on a load
  of every version not yet approved, and an approval of a version is lost on each edit of the
  skill.
- **Serve skills through the extension from a server added at user scope.** Rejected: it loads
  silently, but the user installs it by hand, outside the plugin and its hooks; scripts lose their
  folder on disk; and no evaluation can measure a path the command `claude -p` does not take.
- **Drop Arsenal's own loading for the extension.** Rejected: the extension serves skills alone,
  so agents and commands would lose their path; search, loading by kind and health monitoring have
  no counterpart in it.

## Consequences

- A skill served by Arsenal runs its scripts from a folder on disk, as under the agent's own
  loading.
- Arsenal's skills stay out of the client's own skill listing and its `/` invocation, so forced
  invocation needs channels of Arsenal's own (ADR-0006).
- Arsenal's search and load tools take a fixed share of context in every session, where the
  extension's skills would take a share of the client's own listing for each skill.
- A client serving the extension natively gets no skill of Arsenal through it.
- The revisit conditions are checked by running the same stub probe on a newer Claude Code.
