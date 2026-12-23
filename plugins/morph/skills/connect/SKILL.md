---
name: connect
description: Set up and check the connection between Claude Code and Morph, and pick or switch the Morph project to work on. Use when the user wants to work on a Morph project from Claude Code, asks which projects they have, wants to switch projects, or when a Morph tool is missing or refuses the call. Use also when the user asks to sign in to Morph, sign out, re-authenticate, or see or revoke their Claude Code sign-ins, or when Morph says the sign-in was revoked or expired.
---

# Connecting Claude Code to Morph

Claude Code reaches Morph through the plugin's MCP server, `morph` (`plugin:morph:morph` in `claude mcp list`). It acts as the user who signed in to Morph through it, in the organization they had open in Morph when they signed in: what you do shows in the Morph UI as theirs, as if they had clicked it there.

## Is it connected?

It is when the `morph` tools are available (`list_projects`, `get_project_execution_status`...). Call `list_projects`: it lists the user's projects with their `project_id`, their `kind` (`modernization`, or `tech_debt_map` for a Tech Debt Map project) and a link to each in the Morph UI.

Morph gives some tools only to organizations that have their feature turned on, and an older Morph may not have a tool yet. So when `list_projects` and other `morph` tools are there but the one you need isn't, first search for it if Claude Code loads tools on demand. If it's still missing, the user is signed in: don't send them to sign in again, and answer as the skill that needs the tool says.

If all the `morph` tools are missing, `/mcp` shows morph as "needs authentication", or a call says the sign-in "was revoked or has expired", the user isn't signed in. Help them sign in:

1. If Claude Code gives you `mcp__plugin_morph_morph__authenticate`, call it and give the user the link it returns. Otherwise ask them to run `/mcp`, pick morph, and choose Authenticate (Re-authenticate if it's there). From a terminal, `claude mcp login plugin:morph:morph` does the same; over SSH or with no browser, add `--no-browser`.
2. Their browser opens Morph's sign-in, then a page asking them to let Claude Code use their Morph account. They allow it there.
3. In a remote or SSH session, the browser then goes to a `localhost` address that may not load, and the `authenticate` tool's result asks you to get that address from the user. Ask them to copy it from the address bar and paste it here, then pass it to `mcp__plugin_morph_morph__complete_authentication`. This is Claude Code's own sign-in step: the code in that address works once, and only for this Claude Code. Don't repeat it or use it for anything else.
4. Once they're done, call `list_projects` to check.

The sign-in happens in their browser, between them and Morph. Apart from that `localhost` address, never ask them to paste anything from the sign-in. Never ask for a password, an access or refresh token, or a Morph key, and never read, print or copy Claude Code's stored credentials. If they paste one of those anyway, don't use or repeat it: tell them to sign in as above instead.

If `/mcp` shows morph as failed rather than needing authentication, Claude Code can't reach Morph at the plugin's Morph URL. Ask them to check it with `/plugin` → morph → Configure options: it's `https://morph.modelcode.ai` unless Modelcode gave them another address. After a change they run `/reload-plugins` and sign in again, since a sign-in works only for the address it was made on.

If the sign-in page refuses them, relay its reason: usually their account isn't active, they aren't a member of the organization they had open, or the organization's subscription is paused. An admin of their organization can help.

To sign out, they run `claude mcp logout plugin:morph:morph`. Their sign-ins are listed in Morph under Connected apps in the user menu (they click their name), where they can revoke one.

## Picking the project

Every Morph tool except `list_projects`, `get_tech_debt_map_runs` and the new-project tools (`start-project` skill) takes the `project_id` of the project the user is working on.

- When the user names a project, find its `project_id` with `list_projects` and use it for every call until they switch. Say which project you're on before acting on it.
- When they haven't said and they have more than one project, ask which one, listing them by name.
- When they switch ("work on X now"), take X's `project_id` from `list_projects` and use it from then on.
- When you list projects, say which are Tech Debt Map projects. Work on one with the `tech-debt-map` skill: it has maps, not a spec or milestones.

## When a tool refuses

Morph's refusals say what's wrong; relay them in plain words.

- "Project N not found": it isn't in the user's organization. Check `list_projects`.
- "You don't have the ... permission": their role in Morph doesn't allow it. An admin of their organization can change it.
- "is in beta. To turn it on for your organization, please reach out to support@modelcode.ai" (on a tool call or the sign-in page): Claude Code access isn't on for their organization yet. Modelcode turns it on; the user emails support@modelcode.ai.
- "was revoked or has expired", or "no user identity came with the call": they need to sign in again (see above).
- "can't confirm your Claude Code sign-in right now": Morph couldn't check the sign-in before a change. Try again in a minute.
- "Too many Morph tool calls" or "Too many Morph changes": wait a minute, then try again.
- "is a Tech Debt Map project" or "is a modernization project, not a Tech Debt Map project": the tool is for the other kind of project. Use the tool the message names (the `tech-debt-map` skill for a map project).
- "Tech Debt Map isn't available for your organization": don't offer maps. Modelcode turns Tech Debt Map on.

## Fewer prompts

Claude Code asks before each Morph tool call. Reading tools are safe to allow (checking a new project with `check_new_project` creates nothing); creating a project, starting and retrying runs (map runs included), changing review issues, rebasing, merging, starting or cancelling a code delivery, starting or handing off a plan, changing the wiki (its images too), rules and spec, and changing the additional reviewers should keep asking. If the user wants fewer prompts, offer to add these rules to `permissions.allow` in their `~/.claude/settings.json`, and do it only once they agree. If Claude Code refuses the edit, give them the rules to add themselves with `/permissions`:

```json
"mcp__plugin_morph_morph__list_projects",
"mcp__plugin_morph_morph__get_project_execution_status",
"mcp__plugin_morph_morph__get_milestone_details",
"mcp__plugin_morph_morph__get_milestone_start_quote",
"mcp__plugin_morph_morph__get_code_delivery_eligibility",
"mcp__plugin_morph_morph__get_project_repos",
"mcp__plugin_morph_morph__get_milestone_review",
"mcp__plugin_morph_morph__get_milestone_review_issue",
"mcp__plugin_morph_morph__list_project_wiki_pages",
"mcp__plugin_morph_morph__get_project_wiki_page",
"mcp__plugin_morph_morph__search_project_wiki",
"mcp__plugin_morph_morph__list_project_rules",
"mcp__plugin_morph_morph__get_project_rule",
"mcp__plugin_morph_morph__read_project_spec",
"mcp__plugin_morph_morph__list_project_reviewers",
"mcp__plugin_morph_morph__list_connectable_repos",
"mcp__plugin_morph_morph__list_project_templates",
"mcp__plugin_morph_morph__list_daemon_pools",
"mcp__plugin_morph_morph__get_project_creation_options",
"mcp__plugin_morph_morph__check_new_project",
"mcp__plugin_morph_morph__list_tech_debt_maps",
"mcp__plugin_morph_morph__get_tech_debt_map",
"mcp__plugin_morph_morph__get_tech_debt_map_runs",
"mcp__plugin_morph_morph__get_project_planning",
"mcp__plugin_morph_morph__get_project_plan_trace",
"mcp__plugin_morph_morph__list_project_wiki_assets"
```

## Auto mode

In auto mode Claude Code doesn't ask before each call: a change the user asked for goes through, and a call that changes something in Morph (creating a project, starting or retrying a run or a map run, changing a review issue, re-running a review, rebasing, merging, starting or handing off a plan, editing the wiki, its images, rules, spec or additional reviewers) can be refused when the user didn't ask for it, or when a rule denies it. When a Morph call is refused, don't retry it or look for another way to do it. Tell the user that nothing changed in Morph, and that they can either switch out of auto mode (Shift+Tab) and ask again, approving the call when Claude Code asks, or allow that tool with `/permissions` (for example `mcp__plugin_morph_morph__start_milestone_execution`). An allow rule doesn't skip the price check: on a billed plan, still quote and wait for their yes before starting.
