# Medium and Large jobs

Read this after sizing a job as Medium or Large. It replaces nothing in `SKILL.md`: the standing rules, the Testing block and recipes in `testing.md`, the principles under "What makes the prompt work", and the language rules all still apply.

## How the work is split

Medium and Large prompts always use two phases, and the phases always mean the same thing:

- **Phase 1: Design.** Claude Code, running on Opus, makes every detailed design decision (approach, stack, structure, files, edge cases, test plan) and writes it all to `DESIGN.md`. For anything with an interface it first agrees the look with the user, using clickable mockups. It writes no app code, and it asks the user its questions directly instead of leaving them in the file.
- **Phase 2: Build everything.** Claude Code, running on Sonnet in a fresh session, builds every feature from `DESIGN.md` in one go, under a `/goal` that keeps it working until the evidence shows it is done. Nothing is left for a later phase.

`DESIGN.md` must work on its own, so Phase 1 copies the Phase 2 rules, requirements and checks into it. That way Phase 2 starts with a clean context, on a cheaper model, without paying for Phase 1's file reads on every turn.

### Model routing

Put the strong model where decisions are made and outputs are short, and the cheap model where the typing happens. Most output tokens in a build are code, so the builder runs on Sonnet; the reviewer and the escalation step make up for its weaker judgement.

| Role | Model | Effort | Why |
|---|---|---|---|
| Phase 1: interview, visual concept and `DESIGN.md` | opus | high (Large: xhigh) | Decisions and mockups; every later step builds on them |
| Phase 2: build | sonnet | default medium (Large or tricky domains: high) | Most tokens land here, at about half Opus's price |
| Mechanical side jobs | haiku subagents | default | Finding usages, fixtures, docs lookups, the fresh-clone build |
| Stuck escalation | opus subagent | default | Only when the same check fails twice |
| Final review against `DESIGN.md` | opus subagent, read-only, fresh context | high | A reviewer that didn't write the code finds what the builder missed |
| `/goal` checker | Claude Code's small fast model | n/a | Leave it; a crisp condition matters more |

Don't put the builder on `xhigh` or `max`: at those levels Sonnet starts review rounds of its own, which the scheduled reviewer already covers. Don't suggest `opusplan` (plan mode blocks writing `DESIGN.md`), the advisor (being retired), or ultracode (plans multi-agent workflows for every task and spends far more tokens).

## The template

Drop any section that would be empty. Text in square brackets is filled in per job or removed.

Long prompts are hard to check, so keep it short: say each thing once, one line per requirement, and add no rule the template doesn't have unless the user asked for it or the job clearly needs it. The template is the ceiling for general rules, not a starting point to build on.

```
[One or two sentences: what to build, who it's for, and why.]

Work in two phases. Do Phase 1 now, then stop and wait for me.

## Phase 1: Design
- [Existing code: what to read first and which existing patterns to follow. New project: say the folder is empty.]
- [Thin Medium ideas and every Large job: First describe the idea back to me in a few sentences, then interview me about behaviour, edge cases and tradeoffs until you could write the spec.]
- Decide what you reasonably can yourself. Ask me the rest with the AskUserQuestion tool, never as printed text: one decision per question, short and clear, with what each option means in practice and your recommendation first. Technical terms are fine. If I ask a technical question back, answer it first.
[Visual concept block, for anything with an interface]
- Then write every decision the build needs to `DESIGN.md`:
  - [The key design questions for this job, phrased as what must be decided, not as answers]
  - [Interface: The approved look: colours, type, spacing, components and motion]
  - The stack, every file the project will contain or change, edge cases (including empty, loading and error states), and how secrets and personal configuration stay outside the repository
  - Fast tests that prove R1 to R[n], a headless simulator or browser only where nothing else can, and any check that can't run in the background at all. Ordered build steps, each with the command that proves it works
  - [Large job with clearly independent parts: Which build steps can run as parallel lanes, at most three. A step qualifies only if it touches files no other lane touches and depends on nothing but interfaces fixed in `DESIGN.md`. If none qualify, say so.]
- Start `DESIGN.md` with "## Summary": five to ten sentences on what gets built and the main technical decisions, with reasons. Copy everything from Phase 2 down into it word for word, so it works on its own in a new session. End it with "## Progress": one unticked line per build step.
- Write no app code and install nothing. Finish with a short summary, then stop.

## Phase 2: Build everything
- Follow `DESIGN.md`. If something in it doesn't work in practice, change it there with the reason, then carry on.
- Before any feature code, set up:
  - [New project: The repository, as described under Repository]
  - `.claude/settings.json` with permission deny rules for `Bash(ssh *)`, `Bash(scp *)`, `Bash(sftp *)`, `Bash(mosh *)` and `mcp__claude-in-chrome__*`, and ask rules for `Bash(open *)`, `Bash(osascript *)`, `Bash(cliclick *)`, `Bash(screencapture *)`, `Bash(* --headed*)` and `mcp__computer-use__request_access` [Existing code: added to the existing file if there is one]
  - A committed pre-commit hook that scans staged changes for secrets and blocks the commit on any finding. The README explains how a fresh clone turns it on
  - A short `CLAUDE.md` with the commands to run, test and secret-scan the project, plus the Servers, Testing and Repository rules in one line each [Existing code: added to the existing file, keeping what is there]
  - `.claude/agents/spec-reviewer.md`: model opus, effort high, only the tools Read, Grep and Glob. It checks the code against every requirement and that the listed edge cases have tests, and reports only gaps that affect correctness
- Work through the build steps in order: write the fast tests and see them fail, implement, run the check, tick the step in "## Progress", then commit [new project: and push].
- [Interface: Match the approved mockups in `design/`, comparing background screenshots at the end of each step that changes a screen.]
- Test in three tiers. After each change: only the fast tests for the code you touched. At the end of a build step: the build, all fast tests, and one background check of the screens that step changed, if any; fix everything it shows together, then re-run only what failed. Once, when everything is built: every check under Verify. Reuse builds, and don't repeat a check that passed while its code is unchanged.
- [Large job with lanes: Run the parallel lanes listed in `DESIGN.md` as sonnet subagents, each in its own git worktree and running only fast tests. Merge them one at a time, running the full test suite after each merge, before starting any step that depends on them.]
- Give mechanical side tasks, such as fixtures, documentation lookups and the fresh-clone build, to haiku subagents that return short summaries. If a check still fails after two fix attempts, ask an opus subagent for the root cause and a fix plan.
- Show each check as the command and its summary lines only.
- At the end, run the spec-reviewer, fix all its gaps together, and run it again, at most twice more.
- Keep working until every step is done, and stop only for something only I can do, not to announce the next step. Suggest extras at the end instead of building them.

## Requirements
- R1: [Concrete, checkable behaviour]
- R2: [...]

### Servers
- [The standard Servers line below, word for word]

[The standard Testing block from `testing.md`, word for word, with the recipe lines for this job]

[The standard Repository block below, word for word]

## Out of scope
- [Tempting things to leave out]

## Verify
- V1: [What to check and how, in the background]
- V2: [...]
- [Then the standard checks below, word for word, numbered on]
```

Number the requirements (R1 upward) and the checks (V1 upward) yourself, so the prompt, `DESIGN.md`, the status block and the goal all use the same IDs. Keep the counts in mind: the goal names both ranges.

For existing code, Phase 1 also reads the relevant code, and `DESIGN.md` names which files change and which existing patterns to follow. For a new project, add a requirement for a short README explaining how to run it and how to configure a fresh clone.

### Visual concept (anything with an interface)

Good-looking results come from agreeing on the look before the build, not from an overhaul after it. If the user chose a design template or described a look, `designs.md` says what changes here. Otherwise put this block in Phase 1, together with the lines marked "Interface" in the template:

```
- Agree the look with me first. Make visuals look better.
  - Study [the apps the user named, or: three to five apps with outstanding design, in this category or a neighbouring one] on the web. Borrow what makes their layout, type, colour and motion work, not their logos or artwork.
  - Build three clearly different directions as self-contained HTML mockups in `design/`: the main screen at phone and desktop size, with realistic, fictional content. Don't fall back on cream backgrounds, italic accent words, numbered section labels, monospace labels or pill-shaped buttons. Improve each from its own headless screenshots, then tell me which files to open and ask which I want.
  - Extend my choice to the other key screens and their empty, loading and error states, and get my OK.
```

And under Verify:

```
- Compare screenshots of every screen with the approved mockups in `design/`, at phone and desktop size: they match
```

- **Existing code with an established look:** the new screens should fit in, so replace the study and the three directions with: "Build one mockup of the new screens in `design/` that follows the project's existing visual style, and get my OK."
- **No interface, or a change nobody sees:** leave out the block, the "Interface" lines and the check.
- **Terminal tools and other text output:** leave it out as well, except for full-screen terminal apps, which can use the `console` template.

### Large jobs

- The interview bullet always goes in.
- Phase 1 runs at `xhigh` effort and Phase 2 at `high` (see Running it).
- Large jobs still build everything in Phase 2. Split the work into more build steps inside `DESIGN.md` if needed, but don't split it into more phases.
- Use the parallel lanes bullets only when the idea clearly has independent parts, such as a backend and a separate client that meet at an API that Phase 1 fixes. A typical app's steps share files and depend on each other, and parallel agents there only add conflicts and tokens. Leave the bullets out when in doubt.

## Standard blocks

### Servers (Medium and Large)

Under Requirements, as its own `### Servers` block, word for word, so it also ends up in `DESIGN.md`:

```
- In every phase, never connect to my servers or run anything on them, over SSH or any other way, not even read-only commands. Give me the exact commands instead, in order, with what each does and what I should see, and use the output I paste back. Pushing to GitHub is fine
```

The deny rules in the Phase 2 guardrails enforce this in every permission mode, auto mode included. Pushing to GitHub is unaffected.

### Testing (Medium and Large)

The block, the recipes and the reasons for the settings are in `testing.md`. It goes under Requirements, after Servers.

### Repository: new project

Under Requirements, word for word:

```
### Repository
- Keep the project in a private GitHub repository on my account. Create it with the GitHub command-line tool if that is logged in; otherwise stop and tell me exactly what to create
- Keep it safe to publish: if it became public, nobody could reach my servers or accounts, decrypt my data, or learn anything personal about me
- Nothing sensitive in the files or their history. That covers credentials of any kind (passwords, API keys, tokens, encryption keys, certificates, signing identities), my server addresses, and personal data (real user data, exports, logs, databases, backups). Sample and test data is fictional
- Secrets load at runtime from outside the repository, and security never relies on the code being secret
- Ignore rules cover all of this, local configuration and build output from the first commit on. Example configuration holds placeholders only, and the README explains how to fill it in
```

And under Verify, word for word:

```
- Scan all files and the complete git history with a secret scanner, and review every tracked file for secrets, personal data and server addresses: nothing found
- Clone the repository into a fresh folder and configure it only from the README: it builds and the fast tests pass
- Everything is committed and pushed to the private GitHub repository, and the working tree is clean
```

If the project has no secrets at all (for example a small static app), keep the block anyway: it costs little and protects against secrets added later.

### Repository: existing code

Don't create a new repository. Under Requirements, add: "Keep the repository safe to publish: this change adds no secrets, credentials, deployment-specific addresses or personal data to any tracked file or commit, and any new sample data is fictional." Under Verify, add: "Run a secret scanner over the new commits and confirm it finds nothing" and "Confirm the working tree is clean and everything is committed". Phase 2 commits after each step without the push clause, unless the user says the project is on GitHub. If the user says the existing project isn't on GitHub yet or isn't private, use the full new-project block instead.

### Guardrail check (all Medium and Large jobs)

Under Verify, word for word:

```
- Stage a file with a fake API key: the pre-commit hook blocks the commit. Then remove the file
```

## The Phase 2 goal

A `/goal` command runs Phase 2 until it is finished. Setting a goal starts work right away, using the condition as the instruction. After every turn a separate small model checks whether the condition holds, and Claude Code keeps working until it does. That checker only reads the conversation. It runs no commands and opens no files, so every part of the condition must be something Claude Code proves by showing output in the conversation, and the goal has to name each proof, since the checker can't look up V1 in `DESIGN.md`:

- Start with `/goal Phase 2 in DESIGN.md is finished:` followed by a few words naming the finished project.
- Then: "Read DESIGN.md and its Progress list, then build every remaining step in order as Phase 2 describes." Because it says "remaining", the same line also resumes an interrupted build.
- Then: "End every turn with a status block listing R1 to R[n] and V1 to V[m], each open or done with the test or check that proves it."
- Then: "The goal is met only when your own output in this conversation shows every item done, with no stubs, TODOs or partial features left, including" and name each Verify check in a few words, with its result (for example "a secret scan of all files and the full git history with no findings"). Always add "the spec-reviewer's last report with no open correctness gaps", which Verify leaves out because Phase 2 already runs it.
- End with the constraints: tests are never weakened or deleted to make them pass; it never connects to the user's servers and gives the user the exact commands instead; if something only the user can do blocks the work, such as a GitHub login, it says exactly what it needs. If the project involves a server, also state that server steps count as done once the exact commands, with what each should show, have been given to the user, so the goal doesn't wait on something Claude Code isn't allowed to do.
- Always add: "Test in the background only, never on my screen; a check that can't run that way counts as done once you have asked me and I have done it, allowed it or skipped it." Without the second half the goal would push Claude Code to take over the screen to finish.
- Close with the turn limit: "If 40 turns pass first, stop and report what is left." Use 80 for Large jobs.

Write the goal as one paragraph with no line breaks. `/goal` accepts at most 4,000 characters, and most goals fit in about 1,200. As in the prompt, use project facts only as the user gave them.

## Deliver

Give these, in this order:

1. **The prompt** in one fenced code block so it copies cleanly. If the prompt contains its own code fences, wrap it in four backticks.
2. **Phase 2 goal:** the `/goal` command in its own code block.
3. **Assumptions:** a short list of anything you chose for the user, stated as choices they can change, not as open questions. Omit it if there are none.
4. **Running it:** tailored to the job, in this shape:
   1. Which folder to start in. For new projects: install the GitHub command-line tool and log in with `gh auth login` first, so Claude Code can create the private repository itself.
   2. Phase 1: `claude --model opus --effort high` (Large: `--effort xhigh`). Paste the prompt and answer its questions. For anything with an interface, open the mockups in `design/` and pick one (with a template: review the one mockup); ask for changes now, while they are cheap. Then read the "Summary" in `DESIGN.md`. For a Large job with hard architecture choices, `--model fable` is an option at about twice the price of Opus.
   3. Phase 2, in a fresh session: `claude --model sonnet` (Large or tricky: add `--effort high`). Check that the mode shows auto (Shift+Tab cycles it), so it can work through without asking before each command, then paste the `/goal` line. For an iPhone or iPad app, recommend the Code tab of the Claude desktop app for this phase, with the same model: its simulator pane controls the simulator directly, while the terminal can only do that through computer use or extra tools. To stay in the terminal, suggest installing AXe first (`brew install cameroncooke/axe/axe`).
   4. While it runs, `/goal` with no argument shows the turns and tokens so far; afterwards, `/usage` shows where the tokens went. `/goal` needs Claude Code v2.1.139 or later.
5. **Optional ideas:** at most two extras you left out of scope. Omit them if nothing stands out.

## Example: Medium

User: "a little app to track when i last watered my plants"

```
Build a simple app for tracking when I last watered my houseplants, so I can see at a glance which ones need water.

Work in two phases. Do Phase 1 now, then stop and wait for me.

## Phase 1: Design
- This is a new project in an empty folder.
- Decide what you reasonably can yourself. Ask me the rest with the AskUserQuestion tool, never as printed text: one decision per question, short and clear, with what each option means in practice and your recommendation first. Technical terms are fine. If I ask a technical question back, answer it first.
- Agree the look with me first. Make visuals look better.
  - Study three to five apps with outstanding design, in plant care or habit tracking, on the web. Borrow what makes their layout, type, colour and motion work, not their logos or artwork.
  - Build three clearly different directions as self-contained HTML mockups in `design/`: the main screen at phone and desktop size, with realistic, fictional content. Don't fall back on cream backgrounds, italic accent words, numbered section labels, monospace labels or pill-shaped buttons. Improve each from its own headless screenshots, then tell me which files to open and ask which I want.
  - Extend my choice to the other key screens and their empty, loading and error states, and get my OK.
- Then write every decision the build needs to `DESIGN.md`:
  - How overdue status and days until watering are calculated, including around midnight and time zones
  - How data is stored so it survives a refresh
  - The approved look: colours, type, spacing, components and motion
  - The stack, every file the project will contain, edge cases (including empty, loading and error states), and how secrets and personal configuration stay outside the repository
  - Fast tests that prove R1 to R8, a headless simulator or browser only where nothing else can, and any check that can't run in the background at all. Ordered build steps, each with the command that proves it works
- Start `DESIGN.md` with "## Summary": five to ten sentences on what gets built and the main technical decisions, with reasons. Copy everything from Phase 2 down into it word for word, so it works on its own in a new session. End it with "## Progress": one unticked line per build step.
- Write no app code and install nothing. Finish with a short summary, then stop.

## Phase 2: Build everything
- Follow `DESIGN.md`. If something in it doesn't work in practice, change it there with the reason, then carry on.
- Before any feature code, set up:
  - The repository, as described under Repository
  - `.claude/settings.json` with permission deny rules for `Bash(ssh *)`, `Bash(scp *)`, `Bash(sftp *)`, `Bash(mosh *)` and `mcp__claude-in-chrome__*`, and ask rules for `Bash(open *)`, `Bash(osascript *)`, `Bash(cliclick *)`, `Bash(screencapture *)`, `Bash(* --headed*)` and `mcp__computer-use__request_access`
  - A committed pre-commit hook that scans staged changes for secrets and blocks the commit on any finding. The README explains how a fresh clone turns it on
  - A short `CLAUDE.md` with the commands to run, test and secret-scan the project, plus the Servers, Testing and Repository rules in one line each
  - `.claude/agents/spec-reviewer.md`: model opus, effort high, only the tools Read, Grep and Glob. It checks the code against every requirement and that the listed edge cases have tests, and reports only gaps that affect correctness
- Work through the build steps in order: write the fast tests and see them fail, implement, run the check, tick the step in "## Progress", then commit and push.
- Match the approved mockups in `design/`, comparing background screenshots at the end of each step that changes a screen.
- Test in three tiers. After each change: only the fast tests for the code you touched. At the end of a build step: the build, all fast tests, and one background check of the screens that step changed, if any; fix everything it shows together, then re-run only what failed. Once, when everything is built: every check under Verify. Reuse builds, and don't repeat a check that passed while its code is unchanged.
- Give mechanical side tasks, such as fixtures, documentation lookups and the fresh-clone build, to haiku subagents that return short summaries. If a check still fails after two fix attempts, ask an opus subagent for the root cause and a fix plan.
- Show each check as the command and its summary lines only.
- At the end, run the spec-reviewer, fix all its gaps together, and run it again, at most twice more.
- Keep working until every step is done, and stop only for something only I can do, not to announce the next step. Suggest extras at the end instead of building them.

## Requirements
- R1: Add a plant with a name and a watering interval in days
- R2: Show all plants, with the most overdue first, and a friendly empty state when there are none
- R3: Show days until the next watering, and clearly mark overdue plants
- R4: Mark a plant as watered with one click, which resets its timer
- R5: Edit or delete a plant
- R6: Data survives a page refresh
- R7: Works well on a phone screen
- R8: A short README explains how to run it and how to configure a fresh clone

### Servers
- In every phase, never connect to my servers or run anything on them, over SSH or any other way, not even read-only commands. Give me the exact commands instead, in order, with what each does and what I should see, and use the output I paste back. Pushing to GitHub is fine

### Testing
- In every phase, test in the background only. Never open a window, control my mouse or keyboard, bring an app to the front or use my own browser. That rules out computer use, headed browsers, a visible simulator, AppleScript, and launching or UI-testing a desktop app on this machine
- If a check can't run in the background, don't start it. Finish everything else, then ask me once with the AskUserQuestion tool: what each such check is, why nothing in the background covers it, and how long it needs my screen. Offer three options: I do it myself from your steps, you take over now, or we skip it. Only a clear yes from me allows it, and only for those checks
- Keep this machine usable: one simulator, browser or heavy build at a time, at most two test workers, heavy commands started with `nice`. Shut down everything you started when its check is done
- Test logic and components without a browser. For flows and screenshots use a headless browser, with test reports set to never open by themselves. If you use Playwright, use its test runner or `playwright-cli`, not its MCP server, which opens a visible browser by default
- Check behaviour by reading the page's text and structure. Take screenshots only to judge how it looks

### Repository
- Keep the project in a private GitHub repository on my account. Create it with the GitHub command-line tool if that is logged in; otherwise stop and tell me exactly what to create
- Keep it safe to publish: if it became public, nobody could reach my servers or accounts, decrypt my data, or learn anything personal about me
- Nothing sensitive in the files or their history. That covers credentials of any kind (passwords, API keys, tokens, encryption keys, certificates, signing identities), my server addresses, and personal data (real user data, exports, logs, databases, backups). Sample and test data is fictional
- Secrets load at runtime from outside the repository, and security never relies on the code being secret
- Ignore rules cover all of this, local configuration and build output from the first commit on. Example configuration holds placeholders only, and the README explains how to fill it in

## Out of scope
- Accounts, syncing, notifications, and photos

## Verify
- V1: Test the due-date logic, including a plant watered today, one due today, and one overdue
- V2: Walk through adding, watering, editing, deleting, and refreshing in a headless browser
- V3: Compare screenshots of every screen with the approved mockups in `design/`, at phone and desktop size: they match
- V4: Stage a file with a fake API key: the pre-commit hook blocks the commit. Then remove the file
- V5: Scan all files and the complete git history with a secret scanner, and review every tracked file for secrets, personal data and server addresses: nothing found
- V6: Clone the repository into a fresh folder and configure it only from the README: it builds and the fast tests pass
- V7: Everything is committed and pushed to the private GitHub repository, and the working tree is clean
```

Phase 2 goal:

```
/goal Phase 2 in DESIGN.md is finished: the plant-watering app is fully built and verified. Read DESIGN.md and its Progress list, then build every remaining step in order as Phase 2 describes. End every turn with a status block listing R1 to R8 and V1 to V7, each open or done with the test or check that proves it. The goal is met only when your own output in this conversation shows every item done, with no stubs, TODOs or partial features left, including: passing due-date tests for a plant watered today, one due today and one overdue; a headless walkthrough of adding, watering, editing, deleting and refreshing with data intact; every screen compared with the approved mockups in design/; the pre-commit hook blocking a fake API key; the spec-reviewer's last report with no open correctness gaps; a secret scan of all files and the full git history, and a review of every tracked file, with no findings; a fresh clone, configured only from the README, that builds and passes its fast tests; and git status clean and up to date with the private GitHub repository. Never weaken or delete tests to make them pass. Never connect to my servers or run anything on them; give me the exact commands instead. Test in the background only, never on my screen; a check that can't run that way counts as done once you have asked me and I have done it, allowed it or skipped it. If something only I can do blocks you, such as a GitHub login, say exactly what you need. If 40 turns pass first, stop and report what is left.
```

Running it:

1. Make an empty folder for the app. Install the GitHub command-line tool and run `gh auth login` first.
2. Phase 1: in that folder, `claude --model opus --effort high`, then paste the prompt. Answer its questions, open the mockups in `design/` and pick the look you want, then read the "Summary" in `DESIGN.md`.
3. Phase 2: start a fresh session with `claude --model sonnet`, check that the mode shows auto, and paste the `/goal` line.
