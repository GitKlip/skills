---
name: create-story
description: File GitHub issues as "stories" on the repo's project board — a plain-language top half (user story, intent, acceptance criteria), then implementer details below a rule. Handles one story or a bulk import in dependency order. Use when the user wants to file a feature or backlog item, turn a discussion or playtest feedback into an issue, or says "make this a story", "add this to the board", or "file an issue for X". Also holds the priority criteria: use it to set a story's priority or to regrade the backlog.
---

# Create a story

A story is a GitHub issue that anyone can understand in 30 seconds, followed by what an implementer needs.
It lands on the project board in **Backlog**. `/refine-story` later adds the design and moves it to Ready.

## When to use

| Use this skill | Not this skill |
|---|---|
| Filing a feature, a backlog item, or a bug worth real investigation | A quick bug note with an obvious fix: `gh issue create` is enough |
| Turning a discussion or playtest feedback into an issue | Designing the solution: that's `/refine-story` |
| Importing a file or list of stories in dependency order | Splitting an agreed plan into build tickets: that's `/to-tickets` |

## The format

```markdown
## User story
As a <real role>, I want <capability>, so that <outcome>.

## Intent
<2–5 sentences: why this matters now.>

## Acceptance criteria
- [ ] <checkable outcome>
(3 to 6 items)

---

## Details
<For the implementer: context, scope, out of scope, code links pinned to a commit, references, Depends on.>
```

- **Title:** a tag plus 3–5 plain words, like `[HOST] Mute a player`. Name the task, not the mechanism. Nothing cute.
- **Above the rule: no code.** No file names, function names, identifiers or backticks. Write what a player, host or operator would notice.
- **User story:** a real role that exists in the product, such as a player, a host, the operator or a developer. Never an invented persona with a name.
- **Intent:** the reason, and why now. If you can't state one beyond restating the capability, the story isn't ready. Ask.
- **Acceptance criteria:** outcomes someone can check off, not tasks. "A muted player's actions are not sent to the DM", not "Add a mute button". Put the most important one first.
- **Details:** this is where code goes. Link code with `story.py permalink`, never a branch link. Put `Depends on: #<n> <title>` here, for hard prerequisites only.
- **Tags:** the repo's tags are listed under `tags` in `.claude/board.json`. Use a new tag only after the user agrees, because it creates a new `area:` label.

## Priority

Every story gets a milestone and a priority. The user works from the top of the backlog, so the priority decides where the card lands.
Two questions set it: what happens to people if we don't do this, and which phase does that matter in?

| If we don't do it | Now | Next | Later |
|---|---|---|---|
| **It breaks**: someone gets stuck, an action is misread, the story contradicts itself, or people aren't safe | High | Medium | Low |
| **It's missing**: the product works, but people would enjoy or need something it doesn't have | Medium | Low | Low |
| **Nobody using it notices**: tooling, tidying, leftover data, or a problem no one can hit yet | Low | Low | Low |

- **Phase** comes from the milestone. Read the open ones and their descriptions with `gh api 'repos/{owner}/{repo}/milestones?per_page=100' --jq '.[] | [.title, .description] | @tsv'`. "Now" is the earliest phase that still has open milestones. Pick the milestone whose description fits. If none fits, ask. If the repo has no milestones, treat everything as "now".
- **Urgent** means stop the current story: production is down, data is being lost, there is a security hole, or money is draining, and it is happening now. It is usually empty.
- **Blockers move up.** A story gets at least the priority of any open story that depends on it.
- **Order inside a level:** earlier milestone, then stories that unblock others, then the smaller one. The user may drag any card; that order wins.
- **Grade from what the issue says,** not its title or how recent it is. Finding a bug today doesn't make it High.

Propose the priority with a one-line reason that names the row and the phase, such as "High: it breaks, now. A heal lands on someone the player never chose." The user confirms it in the preview, so don't ask a separate question.

**Regrading.** When a phase ends, or the user asks to prioritize the backlog, read every Backlog and Ready issue, grade each one, and write the grades to a temp file in the format `board --help` gives under `grade`. Run `board grade <file>`, show the user the full list, and wait for an explicit yes. Then run it again with `--apply`.

## Commands

All commands run from the repo. `<skill>` is this skill's directory.

| Command | What it does |
|---|---|
| `python3 <skill>/scripts/story.py lint --title T --body-file F` | Checks the format. Fix every error. Treat warnings as questions. |
| `python3 <skill>/scripts/story.py permalink path/to/file.ts:10-24` | Prints a link to those lines, pinned to the latest pushed commit |
| `python3 <skill>/scripts/story.py create --title T --body-file F --type Feature --priority High --milestone "01 Friends"` | Lints, then creates the issue, labels it, sets the type, milestone and priority, and adds it to Backlog at the bottom of its priority level (inside a level, earlier milestones come first). Reuses an issue with the same title. |
| `python3 <skill>/scripts/story.py verify <n>` | Re-checks the issue as GitHub stored it, plus its label, type, milestone, priority and board column |

## Single story

1. **Get the substance.** You need a real role, a capability, a reason, and enough to write checkable outcomes. If anything is thin, ask. Don't invent a reason.
2. **Read the code** the story touches. Every claim in Details about current behavior must come from a file you read, linked with `permalink`. If you haven't verified something, say it needs confirming.
3. **Draft** the title and body in a temp file. Pick a type: `Spike` for research that ends in a decision, `Feature` otherwise. Pick a milestone and a priority with the criteria above.
4. **Lint** it. Fix all errors.
5. **Preview.** Show the user the title, type, milestone, priority with its reason, and the full rendered body. Ask "Create this? (or name a different priority)" and wait for an explicit yes. "Looks good" counts. Silence or a new question doesn't.
6. **Create** it.
7. **Verify** it. Open what `verify` reports. Fix any problem with `gh issue edit`, then verify again.
8. **Report** the issue URL.

## Bulk import

1. **Read the whole source** and split it into stories. Keep the author's content. Reshape it to the format, but don't rewrite its meaning.
2. **Order by dependency.** Create prerequisites before the stories that need them. If a dependency doesn't match a story in the source, or you find a cycle, stop and ask.
3. **Lint every story.** Fix the format, and list anything you can't fix without the author.
4. **Preview the batch.** Show one line per story: order, title, type, milestone, priority with its reason, depends on. Ask "Create these N stories?" and wait for an explicit yes. One yes covers the batch.
5. **Create in order.** Keep a map from title to issue number, and rewrite each `Depends on: <title>` as `Depends on: #<n> <title>` before creating the story that has it.
6. **Re-run safely.** If the run stops partway, run it again. Stories that already exist come back as `"created": false` with their number.
7. **Verify** every story, then report how many were created and reused, with their URLs.

## Guardrails

- Never create, edit or relabel an issue without an explicit yes to the preview.
- Never link code that isn't pushed. `permalink` refuses it.
- Never state a fact about the code that you didn't read.
- Don't set Size, Sprint or Estimate. Those are decided when work is picked up.
- Don't set any status other than Backlog unless the user asks.

## Example

Title: `[STORY] Show rolls before reveal`

```markdown
## User story
As a player, I want to see what everyone did and rolled while the DM is resolving, so that the wait becomes the best moment of the turn.

## Intent
Right now the shared screen sits on "resolving" for the whole model call. That wait is dead air in every turn. Playtesters asked for exactly this: see the party's actions and rolls before the outcome lands. It needs no new AI calls.

## Acceptance criteria
- [ ] Every party member's action and roll appears on the shared screen as soon as the turn locks
- [ ] They stay visible until the narration lands, and never appear at the same time as it
- [ ] Rolls show the die, modifier and total, never the target number
- [ ] Players see the same thing on their own devices

---

## Details
**Context.** Narration is one blocking structured call ([openrouter.ts#L14](https://github.com/<repo>/blob/<sha>/src/convex/adapters/ai/openrouter.ts#L14)). The shared screen shows a static message meanwhile ([PlayerLobby.tsx#L1360](https://github.com/<repo>/blob/<sha>/src/components/player/PlayerLobby.tsx#L1360)). Locked actions and fulfilled rolls are already in the database.

**In scope.** Shared screen and player app, reading existing queries.

**Out of scope.** Streaming narration. Any change to canonical state.

**References.** Playtest feedback, round 2.
```

## Done checklist

- [ ] Title is a tag plus 3–5 plain words
- [ ] Top half has no code and reads in 30 seconds
- [ ] 3–6 acceptance criteria, each one checkable
- [ ] Every code claim in Details is linked to a pushed commit
- [ ] It has a milestone and a priority, with a reason the user saw
- [ ] The user said yes to the preview
- [ ] `verify` passed, and the URL was reported
