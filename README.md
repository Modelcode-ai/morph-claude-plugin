# Morph for Claude Code

Run your [Morph](https://modelcode.ai) projects from Claude Code. Start a new project from the one you planned with Claude, ask where your milestones stand, start and retry milestone runs, follow them, do a milestone's code review, read and edit the project's wiki, rules and spec, and read and run Tech Debt Maps, without leaving your terminal. Everything you do also shows in the Morph UI, as if you had done it there.

## Install

The plugin needs Claude Code 2.1.186 or later. Check your version with `claude --version`, and update with `claude update`.

In Claude Code:

```text
/plugin marketplace add Modelcode-ai/morph-claude-plugin
/plugin install morph@modelcode-morph
```

If Claude Code asks for a **Morph URL**, leave it as it is unless Modelcode gave you another address. Then run `/reload-plugins`, or restart Claude Code.

Or, from a terminal:

```bash
claude plugin marketplace add Modelcode-ai/morph-claude-plugin
claude plugin install morph@modelcode-morph
```

Then start Claude Code, or run `/reload-plugins` in a session that's already open.

## Sign in

Run `/mcp`, pick **morph**, and choose **Authenticate**. Or, from a terminal:

```text
claude mcp login plugin:morph:morph
```

Your browser opens Morph's sign-in, then a page asking you to let Claude Code use your Morph account. Allow it, and you're connected. With a browser on this machine, there's nothing to copy or paste. Claude Code keeps you signed in until you sign out, the sign-in is revoked, you don't use it for 30 days, or 90 days pass. It also ends if your Morph account or your organization stops being active, or if Claude Code access is switched off for your organization.

Claude Code acts for you, in your Morph organization.

**Over SSH, or with no browser:** run `claude mcp login plugin:morph:morph --no-browser`. Claude Code prints a link. Open it in a browser on any machine and sign in. After you allow Claude Code, the browser goes to a `localhost` address, which may not load: copy that address from the address bar and paste it into the terminal when Claude Code asks. If you sign in from the chat instead, Claude Code gives you the link there and asks you to paste the `localhost` address back into the chat. That's fine: the code in it works once, and only for this Claude Code.

**Signing out:** `claude mcp logout plugin:morph:morph`, or `/mcp` → morph → **Clear authentication**.

**Seeing and revoking sign-ins:** each sign-in shows in Morph under **Connected apps** in the user menu (click your name), where you can revoke it. Morph also emails you when Claude Code is connected to your account.

## Use it

Talk to Claude Code as you would to a teammate:

- "Plan the billing project." or `/morph:plan-project billing`. Claude Code interviews you, reads the code and records each decision, open question and phase in a planning record that teammates can add to. When you're done, it uploads the plan to the project's wiki (`plan/` pages) and opens the project: the goals drawer is filled in from the plan, and you approve it there. Morph's spec keeps the plan's decisions, and its milestones follow the plan's phases. Planning in Claude Code is turned on per organization.
- "Start this project in Morph." after you planned it with Claude Code. Claude Code picks the repos, the name, where it runs (Modelcode Hosted or your self-hosted daemon) and the modernization goal, or a template, checks them with Morph and shows you the proposal. Once you say yes, Morph creates the project and starts generating its spec.
- "What are my Morph projects?"
- "What's the status of the calculator project?"
- "Start milestone 1." On a billed plan, Claude Code shows the price first and starts only after you say yes.
- "How is milestone 1 doing? Tell me when it's done."
- "Milestone 2 failed. Why? Retry it."
- "Clone the project's repos." then "Review milestone 1." Claude Code checks out its branch, summarizes the review issues and links to the review in Morph, where you can also fix them in its chat with Morph's agent.
- "Fix issues 1 and 3.", "Commit and push.", "Ignore issue 2.", "Add an issue: Divide ignores a zero divisor.", "Re-run the review.", "Rebase it.", "Merge all PRs."
- "Set up CodeRabbit and our review skill on this project.", "Why did the CodeRabbit check fail?" Claude Code asks which bots or skills you want, shows you each reviewer before saving it, and checks it with your own access to the git host. A bot that hasn't reviewed anything yet is checked on a test pull request Morph opens and then closes. Morph then waits for each reviewer's review of every milestone pull request and, when Fix review issues automatically is on, fixes the findings within each reviewer's fix scope. Before milestone 1, Claude Code asks whether you want any, as the Morph UI does.
- "Can we deliver what's merged so far to main?" Claude Code shows what the delivery includes and what it leaves out, and opens the delivery pull requests only after you say yes.
- "What does the wiki say about authentication?", "Add a rule: log every new function's arguments.", "Add a bullet to the spec's scope."
- If your organization has Tech Debt Map: "How much tech debt does billing have? Map it.", "Explain the billing map's security findings.", "How did the score change since the last map?", "Run the map again.", "Start a project from the Django upgrade card." Claude Code says how many map runs are left this month before it uses one.

Claude Code asks before each call to Morph. You can allow the read-only ones for good: ask it to "allow Morph's read tools".

In auto mode, Claude Code doesn't ask before each call. It makes the changes you ask for, such as starting a run when you say "start milestone 1", and can refuse a change in Morph that you didn't ask for. To let a refused call through, switch out of auto mode (Shift+Tab) and ask again, then approve it when Claude Code asks. Or allow it for good with `/permissions`, for example `mcp__plugin_morph_morph__start_milestone_execution` to start runs. To keep Claude Code from making a change, deny its tool with `/permissions`. On a billed plan, Claude Code still shows the price and waits for your yes before starting a run.

## What it can't do yet

Pausing or steering a running agent, approving a project spec, changing a rule's status (draft, published or archived), planning a roadmap, adding an ad-hoc milestone or an upstream sync, and adding, removing or renaming a project's repositories still happen in the Morph UI. Claude Code gives you the link.

## Troubleshooting

- **`/mcp` says morph "needs authentication", Morph's tools are missing, or a call says your sign-in "was revoked or has expired".** You aren't signed in, or your sign-in ended: you signed out, it was revoked in Connected apps, it expired, or Claude Code access was switched off for your organization. Sign in again: `/mcp` → morph → **Authenticate** (or **Re-authenticate**).
- **`/mcp` says morph failed to connect.** Check the Morph URL: `/plugin` → morph → **Configure options**. It's `https://morph.modelcode.ai` unless Modelcode gave you another address. After changing it, run `/reload-plugins` and sign in again: a sign-in works only for the address it was made on.
- **Morph refused the sign-in.** The page says why. Usually your Morph account isn't active, or your organization's subscription is paused. Ask an admin of your organization.
- **"… is in beta. To turn it on for your organization, please reach out to support@modelcode.ai".** Claude Code access isn't on for your organization yet. Email support@modelcode.ai to turn it on.
- **"Morph can't confirm your Claude Code sign-in right now".** Morph couldn't check your sign-in before a change. Try again in a minute.
- **"Project N not found".** The project isn't in your organization. Ask "What are my Morph projects?" to see the ones you can open.
- **"You don't have the … permission".** Your role in Morph doesn't allow that action. Ask an admin of your organization.
