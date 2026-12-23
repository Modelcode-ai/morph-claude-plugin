# Planning record templates

Copy these when creating a record. Keep the headings so other sessions can find things.

## README.md

````markdown
# Plan: <name>

<One sentence: what is being planned.>

**Status:** interviewing | researching | deciding | phasing | ready to converge | converged
**Next step:** <what happens next, and who does it>

## Contributors
- <name> (<role>), first session <date>

## Open questions
- Q<n>: <question> (for <person>). Converging waits until none is left.

## Picture

```mermaid
flowchart LR
  subgraph today["Today"]
    a["<part> (<repo/path>)"]
  end
  subgraph target["Target"]
    b["<part> (<repo/path> or unchecked)"]
  end
  a --> b
```

## Files
goal.md, decisions.md, questions.md, artifacts.md, findings.md, constraints.md, existing-work.md, phases.md, sessions.md, spec-draft.md
````

## goal.md

```markdown
# Goal (draft for Morph)

**Modernization Goal**
<What changes and for whom. The outcome, how it is judged done. 1-3 short paragraphs.>

**Additional Instructions**
- Follow <repo>'s <rules files, by path>.
- <Size limit per reviewable piece.>
- <What to do when something is undecided: file it, don't decide it.>
- <Artifacts to start from, by path or URL.>

**Project Scope**
<Repos and areas in scope, branches.>
Out of scope: <...>
```

## decisions.md

```markdown
# Decisions

## D<n>: <short title>
- **Decision:** <what>
- **Decided by:** <person>, <date>
- **Asked:** Q<n>: <the question as put> (or "not asked: <how it came up>", with no Options or Recommendation)
- **Options:** <each option offered and what it changes>
- **Recommendation:** <the option recommended and its trade-off>
- **Their words:** "<quote>" (or "accepted the recommendation")
- **Why:** <reason>
- **Alternatives:** <what else was considered and why not>
- **Affects:** <phases, artifacts, constraints>
```

## questions.md

```markdown
# Open questions

## Q<n>: <question>
- **For:** <person who should answer>
- **Blocking:** yes | no (<what waits on it>)
- **Options:** <each option and what it changes>
- **Recommendation:** <answer and trade-off>
- **Context:** <findings, with sources>
- **Raised by:** <person or session>, <date>

## Closed
- Q<n>: <question>. Closed by D<n> (<answered | meanwhile: left out / default / waits; real answer owed by <person>>).
```

## artifacts.md

```markdown
# Artifacts

| # | Name | Role | Where (pointer) | Pinned version | Owner | Used for | Reachable from runs? |
|---|---|---|---|---|---|---|---|
| A1 | | Source / Target / Standard / Baseline / Derived | `repo/path@commit`, URL, or "local to <person>: <path>" | | | | yes / no / unknown |

## Notes
- <What each artifact covers and what it doesn't. Gaps between source and target.>
```

## findings.md

```markdown
# Findings

## F<n>: <short title>
- **Finding:** <what is true>
- **Source:** `repo/path:line`, URL, or "user said, <date>"
- **Matters because:** <which decision, phase or question it affects>
- **Found by:** <person or session>, <date> (name the contributor or project whose research it came from)
```

## constraints.md

```markdown
# Constraints

| # | Constraint | Source | Applies to |
|---|---|---|---|
| C1 | | `repo/CLAUDE.md:<line>` or "user, <date>" | |
```

## existing-work.md

```markdown
# Existing work

| What | State (done / in progress / planned) | Owner | Tracked in | Overlaps phase |
|---|---|---|---|---|

## Related Morph projects

| Project | Owner | Covers | Overlaps this plan | Reusable for this plan | Decision |
|---|---|---|---|---|---|
| <id> "<name>" | | | | | reuse / ignore / merge / retire (D#) |
```

## phases.md

````markdown
# Phases

## Order

```mermaid
flowchart TB
  p1["P1: <title>"] --> p2["P2: <title>"]
  p2 -.->|"<fallback condition>"| p3["P3: <title>"]
```

## P<n>: <title>
- **What:** <the change, in a few lines>
- **Size:** <estimate, against the limit>
- **Depends on:** <phases, systems> (source, or "unchecked: checked at <when>")
- **Builder:** <who> (rule: D#)
- **Must not touch:** <...>
- **Artifacts:**
  - Source: <A#>
  - Target: <A#>
  - Standards: <A#>
  - Baseline: <A#>
- **Done when:** <checks>
- **Open:** none (a phase is handed off with no open item; name the decision that closed each)

A phase or decision replaced by others keeps its section, with this line first under its heading:

- **Superseded by:** <new IDs>
````

## sessions.md

```markdown
# Sessions

## <date>, <contributor>
- Added: <IDs and what they are>
- Changed: <IDs>
- Superseded: <old ID> by <new ID>
- Questions opened: <Q#>; closed: <Q#>
- Handed off: <yes, version N, with the note "..."; or no>
```
