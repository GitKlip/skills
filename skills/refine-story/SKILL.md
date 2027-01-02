---
name: refine-story
description: Refine the next Backlog issue on the project board into a Ready issue with an agreed design, by interviewing the user. Pass an issue number to refine that one instead.
disable-model-invocation: false
argument-hint: "[issue-number]"
---

# Refine story

Turn one issue into something an unattended agent can build without asking anyone anything.
The output is a `## Design` section in the issue body, and the issue moved to **Ready**.
`build-ready-features` picks up only Ready issues that have that section, so the heading must be exactly `## Design`.

The board is read and changed with the `board` command (`board --help`). It reads `.claude/board.json` at the repo root.
If that file is missing, ask the user for the board owner and project number, and write it.

## 1. Pick the issue

- If an issue number was passed, use it, whatever column it is in.
- Otherwise run `board list Backlog`. It is in priority order, and the last column names the open issues each one waits on. Take the first issue that waits on nothing. Show the next four like it too, in one line each with their priority, so the user can swap. Name any higher issue you skipped and what it waits on.

Then move into the issue's worktree, and do all of this skill's work there:

- Name the branch now: the issue number, an underscore, and 2–3 lowercase words naming the task's concept, joined by underscores (for #194 "Ways to make a character": `194_forge_doors`).
- Run `issue-worktree <n> <branch>`. It prints the worktree's path, creating it if needed, or returns the existing one (in which case it keeps its branch name). `cd` there, and stay there.
- Set the worktree up the way the agent docs say (dependencies, env file check).
- Never edit the main checkout. The user may be working in it, or have another issue open in another worktree.

## 2. Build your own view first

Read the issue and its comments (`gh issue view <n> --json title,body,comments --jq '.title, .body, (.comments[].body)'`), any issues it links to, the code it touches, and the project's agent docs (the root AGENTS.md or CLAUDE.md, the AGENTS.md or CLAUDE.md in every folder whose code the issue touches, and any decision log they point to).
Form a recommendation before asking anything. Never ask what the code or docs already answer.

Decide whether the issue changes anything a user sees: a new or changed screen, component, layout, flow or visual state. If it does, say so in your first message, because step 3a then applies.

## 3. Interview

Load the `grilling` and `domain-modeling` skills. That pair is what `/grill-with-docs` runs, and it can't be called from another skill because it is user-only.
`grilling` drives the interview. `domain-modeling` challenges fuzzy terms and records them as they are resolved: terms go in `GLOSSARY.md`, and the rare hard-to-reverse decision goes in an ADR.
Follow the project's agent docs on where decisions and terms go and how ADRs are numbered and titled. Without such guidance, use `domain-modeling`'s defaults (`docs/adr/`, `GLOSSARY.md`).
Record in the issue's design which ADRs this refinement created, so the implementer reads them. They are committed on the issue branch in step 5 and reach the default branch with the PR, so the user reviews them there.

Steer the questions toward what an unattended implementer would otherwise have to guess:

- the behavior a user sees, including edge cases and failure states
- what is out of scope
- which existing patterns, modules or conventions to follow, and which to avoid
- how "done" is verified: tests that should exist, and any manual or visual check

When a question is how code should tell what some text means (prose, a player's words, a model's answer), one option must be asking a model, and it is the default recommendation. Never offer only word lists, patterns or stop lists, even when the issue suggests them (#332 did, and the list had to be deleted at ship time).

When a design promises that something sent outside the app carries "no X" (no story text, no personal data), list every field that is sent, including error messages, and say what happens to each. wego-rpg #378 filtered the extra fields but sent error messages "as written", and those can quote a model's whole answer.

The decisions are the user's. Your recommendations are proposals until the user replies. These rules override `grilling`'s round format:

- Ask at most 4 questions per round, the most consequential first. Hold the rest for later rounds.
- Under each question, write `**My recommendation:** <answer>`. Never start it with "Yes", because that reads as if the question was already answered.
- End every round with this line, then stop and wait for the reply:
  `Reply per question — "1 yes", "2 no: <what instead>", or "all yes".`
- Only treat a decision as settled after the user has answered it.

If the work is bigger than one reviewable PR, say so and propose a split. Either narrow this issue and file the remainder as new Backlog issues, or stop and leave the user to run `/to-tickets`.

## 3a. Prototype every UI change

If the issue changes anything a user sees, a prototype is required, not optional. Don't wait for the user to ask, and don't skip it because the interview went smoothly: an unattended implementer guesses the look far more often than the behavior.
Build it once the first interview round has settled what the user sees and does, so the prototype shows decided behavior. Load the `ui-prototype` skill and follow it. It builds the prototype from the app's real screens on fake data, with a `now` variant next to each new one, so the user judges the design inside the app and not as a separate mockup.

Skip it only when the visible change is trivial: copy text, one label, one extra field in an existing form that already shows the pattern. When you skip it, say so in one line with the reason, and the user can overrule you.

Outside UI, offer a logic prototype (the `prototype` skill's logic branch) when the interview stalls on whether a state model feels right. Skip it for anything a sentence can decide.

Build it in the issue's worktree, in the prototype folder the agent docs name. It is committed on the issue branch, so the implementer and reviewers can open it from any checkout, and the implementer deletes it before opening the PR. It never goes on the default branch.

Only for a brand-new screen with no existing parent, you may also offer v0 (v0.app). The user runs it by hand, so give them a prompt to paste into v0, in one fenced block, with: the screens and what the user does on each, the dummy data as a short JSON sample, the project's stack and component library, the look of the existing pages from the code you read, and a request for 2–3 clearly different variants. Then wait for the v0 link, and rebuild the chosen one with `ui-prototype` on the app's components before recording it.

Once the user has picked a variant, `ui-prototype` takes the screenshots. Record under **Prototype** in the design:

- the folder, linked pinned to a commit, and the chosen variant
- how to run it and the URL of each screen and starting state, for the chosen variant and `now`
- each copied file, the real file it came from, and the commit it was copied from
- the chosen layout in words, so the design reads on its own

## 3b. Check your assumptions

Before you draft, list everything you are assuming that the user has not explicitly confirmed. That includes facts you found in the code that shaped a decision, conservative defaults, and anything you decided without asking. Number each one, and give the evidence for any fact in one line.
If the design spawns a child process of a script, one assumption must say whether the child inherits the parent's environment or loads its own, checked against CI, where `.env.local` doesn't exist (#313's child `--env-file=.env.local` would have died there).
End with `Anything wrong or missing? Reply "all good" or correct by number.`, then stop and wait. Don't draft until the user replies.

## 3c. Check the priority

Check the issue's priority against the **Priority** section of the `create-story` skill, using what the interview taught you. Say nothing if it still holds. If it changed, or the issue has none, propose the new one with a one-line reason next to the design in step 4. After the user agrees, run `board priority <n> <level>`.

## 4. Write the design

Draft the section below and show it to the user. Revise it until they approve.

```markdown
## Design

**Approach** — what will be built, in a few sentences.

**Decisions**
- <decision> — <why>; rejected <alternative> because <reason>

**Touches** — files or modules expected to change.

**Acceptance criteria**
- [ ] <observable behavior, written so a test can check it>

**Prototype** — the prototype folder, linked pinned to the commit (`https://github.com/<repo>/tree/<sha>/<folder>`); variant <name>. Run: `<command>`, then open these URLs (chosen variant and `now`): `<URL per screen and phase>`. Copies: `<copy>` ← `<original>` @ `<sha>`, one per line. What it settled and the chosen layout in words. For a UI change with no prototype, write why it was skipped. Omit this line only when nothing a user sees changes.

**Verification** — the tests to add, and how the agent checks the result in a browser if the change is visible. A step that spends money on real models (an eval, a story run) says "ship-story runs it", not "the implementer runs it": the unattended build may not spend money. Also name:
- **Keyless full-game test**: for any change to the turn pipeline or core game loop, the test that plays a whole game with no keys or network (the project's agent docs name it), or "none" and why.
- **Small real-model check**: for a change that affects what the models are asked or how their answers are used, the scenario, the number of turns, the number of runs, and what to look for in the output (errors, refusals, contradictions, or something the design names). The project's shipping doc names the size and budget of a small check; stay inside them. If the change affects no model behavior, write "none" and why.

**Human test** — the 2–5 things the user should try on the PR's preview before merging, as steps.

**Out of scope** — what not to do, even if tempting.
```

Keep the existing issue body. Replace an existing `## Design` section if there is one, otherwise append it.
Write the body to a temp file and run `gh issue edit <n> --body-file <file>`, which avoids shell-quoting problems.

## 5. Commit, push, mark it Ready

1. In the issue's worktree, commit the doc changes and the prototype on the issue branch, as separate commits. Run the project's format command on the changed docs first. Use `--no-verify` only if the agent docs allow it for commits with no product code (these hold none). Tests gate the push and CI, not the commit hook.
2. Before pushing, check the agent docs for what a push triggers (a preview deploy, a backend deploy). If they say a push deploys anything shared, follow what they say, and tell the user before you push. Then push the branch (`git push -u origin <branch>`).
3. Stop the dev server you started (kill its process; don't leave it running in the background). Restore every file it rewrote, the way the agent docs say (for example `git checkout <file>`), and check `git status` is clean: the build loop won't start in a dirty worktree.
4. If the design links the prototype, put the pushed commit's SHA in that link, then update the issue body again. Then tell the user the GitHub link, plus the run command and URLs from step 3a.
5. Run `board set <n> Ready --by-priority`, so it goes below the Ready issues of the same or higher priority. Higher priorities get built first, then earlier milestones, then the issues refined earlier. Confirm in one line, and offer to refine the next one.
