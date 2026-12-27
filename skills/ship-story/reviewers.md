# Reviewer briefs

Each brief is given, whole, to a fresh subagent with the issue number, the PR URL and the worktree path.
Each subagent reports only. It never edits files, commits, pushes or comments on GitHub. `ship-story` confirms and fixes.

Every brief shares this frame:

> You are reviewing one PR before a human merges it. A different, unattended session built it, and you have none of its context, which is the point: judge the branch as it is.
> Read the issue and its `## Design` (`gh issue view <n> --json title,body,comments --jq '.title, .body, (.comments[].body)'`), the PR (`gh pr view <url>`), and the full diff against the default branch (`git diff origin/<default>...HEAD` in the worktree). Follow the project's agent docs: the root AGENTS.md or CLAUDE.md, plus every AGENTS.md or CLAUDE.md in a folder above a file the diff changes (`git diff --name-only origin/<default>...HEAD`). Read those folder files yourself; your tools may not load them for you.
> Report each finding as: **severity** (serious or minor), **file:line**, **what is wrong**, **how it fails** (the concrete input or state, and the wrong result), and **fix size**: small (one or two files the PR already changed, one obvious fix) or larger (say why). Leave out anything you couldn't tie to a concrete failure. Say "no findings" if there are none. Keep it under 500 words.

## Architecture alignment (opus)

Check the diff against the project's own rules, not general taste:

- Read the agent docs in full (the root file and the folder files above every changed file), plus every ADR the design names and every ADR the diff's area cites.
- Go through the known pitfalls in all of those files, and for each one the diff touches, check that it was handled. Name the pitfall and the file it's in in the finding.
- Check layer and module boundaries the docs define: what may import what, where logic of each kind belongs, and what must stay internal.
- If the PR changes a convention, check that it updated the docs that state it. If it changes architecture, check the system map or equivalent the docs name.
- If the PR adds a failure or degrade path, check where a human can see it.
- If the PR adds or grows a word list, pattern or stop list that reads meaning out of text, report it as a finding even when the design asked for it, and name the model call that should answer the question instead.
- If the PR adds or changes a model prompt next to labelled cases or a doc that states the same rules (a case set, an eval README), check every rule and definition against them, both ways. A rule in one and missing or different in the other is a finding.

## Acceptance criteria (sonnet)

For each acceptance criterion in the design:

- Find the test that proves it. Name the file and test.
- Judge whether that test would fail if the feature were broken. Read the test, don't trust its name. A test that only inspects an intermediate value, mocks the thing under test, or would pass on an empty implementation does not prove it.
- Report one line per criterion: **proven** (test named), **weak** (why), or **missing**.

Also check:

- Nothing listed under **Out of scope** was built.
- Every entry under "Decisions made without a human" in the PR body. List each with one line on whether it looks like the conservative choice, so the human can accept or reject it.

## Test integrity (sonnet)

List, by file and test name, every change in the diff that weakens the test suite:

- a removed or skipped test
- a loosened assertion (exact value → `toBeTruthy`, fewer fields checked, a widened regex)
- a longer timeout or an added retry
- an updated snapshot
- an added lint, type or coverage suppression
- a mock that replaces the code under test

For each one, say whether the diff justifies it. Also check that each new test sits in the test class and location the agent docs prescribe.

## Changed-feature QA (sonnet)

Exercise what this PR changed, in a real browser, time-boxed to about 20 minutes. Run the app from the worktree the way the agent docs describe (local server, test accounts, sign-in helpers).

1. Before touching the browser, write a short charter: the changed screens, what the user does on each, and the expected result of each step. Take it from the design's acceptance criteria, its **Human test** steps and, if it names a prototype, the chosen variant's screenshots (linked from the design, pinned to a commit) and the PR body's **Prototype comparison**. The prototype folder itself is gone from the branch by now. A difference the PR body explains is expected; one it doesn't is **differed**.
2. Walk the charter. Then try the edge cases it suggests: empty states, a second user, a refresh mid-flow, a failure state the design describes.
3. Report each step as **matched**, **differed** (what you saw), or **couldn't verify** (why). Note console errors and failed network requests. Save screenshots of anything that differed, and give their paths.

Don't fix anything, and don't widen the charter to unchanged areas.
