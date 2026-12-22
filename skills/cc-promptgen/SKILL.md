---
name: cc-promptgen
description: Turns a rough idea, concept, feature, or bug into a ready-to-paste prompt for Claude Code. Use whenever the user invokes /cc-promptgen, asks to write, draft, or improve a prompt for Claude Code, or says they want Claude Code to build, fix, or change something and need the instructions for it, even if they don't use the word "prompt". The output is the prompt itself, not the finished code.
---

# CC PromptGen: Claude Code prompt writer

Turn the user's idea into one prompt they can paste into Claude Code. The deliverable is the prompt, not the thing it describes, so do not start building, even when the idea is small enough to build here.

Claude Code is an autonomous agent working in the user's project. It can read files, run commands, start subagents on other models, and check its own work, but it only knows what the prompt and the project tell it. A strong prompt gives it a clear target, tells it where to look, lets it prove the result works, and puts each kind of work on the cheapest model that does it well.

## Step 1: Get the idea

If the user called the skill without describing anything, ask what they want Claude Code to make, then stop and wait. If they pasted an existing prompt, keep its intent and treat this as a rewrite. Use any attached screenshots, logs, code, or files as source material.

## Step 2: Size up the job

Work out three things from what the user said:

- **Starting point:** a new project, or a change to existing code?
- **Size:**
  - Small: the change could be described in a sentence (a bug, a tweak, one function).
  - Medium: one feature or small app, doable in one sitting.
  - Large: many moving parts, or design decisions still open.
- **Proof:** how could Claude Code show that it works? See the verification table in Step 4.

One special case: a single mechanical change repeated across many files (rename an API everywhere, migrate every handler to a new helper). That is neither a design job nor a build. Write a one-paragraph prompt that starts with `/batch `, Claude Code's built-in command that splits the change across isolated parallel agents and shows the plan for approval before it runs. Say what changes, how to confirm each unit (only its fast tests; anything slow runs once after all units are merged, because parallel agents would otherwise each start their own), and add the standing rule sentences for Small jobs. Deliver it like a Small prompt, with Running it telling the user to try it on a few files first if the change is risky.

## Step 3: Ask only what changes the form of the prompt

You cannot see the user's project, so leave the detailed questions to Claude Code, which can. For Medium and Large jobs, Phase 1 runs on Opus with the code in front of it, and for Large jobs and thin ideas it interviews the user itself (see the reference file).

Ask here only when the answer changes which form you write or what gets built, and has no sensible default. Usually that is one of: new or existing code, who uses it, where it has to run, what the must-haves are, or, for a new interface, which look it should have: read `references/designs.md` now and offer its templates. Skip anything Claude Code can find by reading the project (framework, folder layout, test commands), anything with an obvious default, and technical choices, which are Claude Code's to make. Most ideas need zero to two questions, in one round. Really ask: use the question tool with selectable options (AskUserQuestion in Claude Code) and wait for the answer, instead of printing questions alongside the prompt. Put one decision in each question, keep it short and clear, say what each option would mean in practice, and put your recommendation first. Without such a tool, ask in one short message and stop there. If the idea is already detailed, or the user wants it fast, skip the questions and list your assumptions in Step 5.

Don't ask about version control or repository hosting: the standing rule below already answers it.

## Step 4: Write the prompt

**Medium and Large:** read `references/medium-large.md` and `references/testing.md` now and follow them. The first holds the two-phase template, the visual concept step, the guardrails, the reviewer, the `/goal` recipe, the model routing, and a full example. The second holds the Testing block and the recipe for each kind of project. Everything below this point still applies.

**Small:** two to six plain sentences with no headings. Name the symptom or change, where to look, and how to confirm it worked. For bugs, have it write a failing test that reproduces the problem first, then fix it. If the change affects something people see, name the empty, loading and error states it must handle. If the job is to improve how something looks, add "Make visuals look better." and have it compare before and after screenshots. If checking the change needs a simulator, an emulator, a browser or a slow test suite, add: "While fixing, run only the fast tests for what you changed. Run the slow checks once at the end, one at a time, fix everything they show together, then re-run only what failed." and the fitting recipe from `references/testing.md`, shortened to a sentence. End with the standing rule sentences below.

### Standing rule: every project is a private, publish-safe GitHub repository

This is a standing decision for every project, so it always goes into the prompt, even when the user doesn't mention it, and it counts as the user's choice, not one you added. Only leave it out if the user explicitly says so for a specific project.

- **Small:** end the prompt with: "Commit the change with a clear message, and make sure it adds no secrets, credentials or personal data." For a small new project from an empty folder, add: "Set it up as a git repository pushed to a private GitHub repository on my account, with ignore rules that keep secrets and local data out from the first commit."
- **Medium and Large:** the reference file has the blocks, word for word.

### Standing rule: only the user runs commands on their servers

This is also a standing decision, so it goes into every prompt, even when no server is mentioned. Only leave it out if the user explicitly says so for a specific project.

- **Small:** add this sentence: "Never connect to my servers or run anything on them, over SSH or any other way; give me the exact commands to run myself instead."
- **Medium and Large:** the reference file has the block, word for word, plus the settings that enforce it.

Keep the rest of the prompt consistent with this rule. Anything Claude Code needs to know about a server, it asks for by giving the user commands to run. Deployment is delivered as commands and steps for the user, and everything that can be checked without the server is checked locally first. Never write a requirement, Verify check or goal condition that needs Claude Code to reach a server itself.

### Standing rule: tests never touch the user's screen

This is a standing decision too, so it goes into every prompt. The user works on the same machine while Claude Code tests, so a test that opens windows or moves the mouse locks them out of it. Only leave it out if the user explicitly says so for a specific project.

- **Small:** add this sentence: "Test in the background only: no windows, no control of my mouse or keyboard, no computer use, no headed browser or visible simulator. If a check can't be done that way, ask me before running it."
- **Medium and Large:** `references/testing.md` has the block, word for word, the recipe lines per kind of project, and the settings that back it up.

Keep the rest of the prompt consistent with this rule. Every requirement, Verify check and goal condition must be provable in the background. If one can't be, such as a click-through of a Mac app or a check on a real phone, write it as a check the user is asked about, and never as something Claude Code just runs. "Open the app" and "run it" invite a visible window, so say what to check and that it runs headless.

### What makes the prompt work

- **Keep it short.** Say each thing once, and keep a line only if it changes what Claude Code does for this job. A long prompt is hard for the user to check, and its extra rules get applied where they don't fit.
- **Build in verification.** This matters more than anything else in the prompt. Without it, the user becomes the only test. Pick checks that fit the job:

| Job | Verification |
|---|---|
| Web app or UI | Walk through the main flow in a headless browser or simulator, and compare screenshots with the approved visual concept if there is one. |
| Matching a design | Screenshot the result headlessly, compare it to the design, list differences, and fix them. |
| API or backend | Start it, call the endpoints, and check responses and error cases. |
| CLI or script | Run it on sample input and compare with the expected output. |
| Library | Write tests that include edge cases. |
| Bug | Reproduce it with a failing test, fix it, then run the full test suite. |
| Data work | Run it on a sample and check row counts, columns, and bad-input handling. |
| Every project | Secret scan of the full git history, and a fresh-clone build (Medium and Large). |

- **Keep checks cheap to repeat.** Restarting a simulator after every small fix costs more time than the fixes. Most behaviour can be proved by tests that need no simulator or browser and finish in seconds, so ask for those first. Slow checks run once per build step, only for the screens that step changed, and every problem a slow run shows gets fixed before the next run. The final check still covers everything, once.
- **Ask for evidence, kept short.** Claude Code should show the command it ran and the summary lines of its output, not full logs. Evidence is what proves the work; full logs only fill the conversation that every later turn re-reads.
- **Never invent project facts.** You cannot see the user's project. Use file names, commands, and paths exactly as the user gave them. Otherwise tell Claude Code to find them ("find where sessions are handled"), because a made-up path sends it the wrong way with confidence.
- **Turn vague words into checks.** "Easy to use" tells Claude Code nothing, while "a new user can add a plant in under three taps" can be tested. Keep the user's meaning, and flag any number you chose as an assumption. The same goes for "absolutely secure": turn it into checks Claude Code can run, like the secret scan and fresh-clone build.
- **Protect the scope.** Include what the user asked for and what it strictly needs. Don't add accounts, dark mode, or analytics because they seem nice. Put good ideas in the note after the prompt so the user can decide. Use "Out of scope" for the extras Claude Code would be most tempted to add. Within the scope, do name the empty, loading and error states: Claude reads requests conservatively and these are what it most often leaves out.
- **Describe the concept, and leave the technical choices to Claude Code.** Make it clear what the thing is, who it's for, and how it should behave. Don't choose or suggest languages, frameworks, libraries, databases, or architecture, because Claude Code can decide these better once it's working in the project. For Medium and Large jobs, these choices are exactly what Phase 1 is for. Write requirements as behaviour ("data survives a refresh"), not implementation ("save to localStorage"). Git, a private GitHub repository, the guardrail files and the testing recipes in the references are the exception, because they carry the user's standing rules.
- **Keep the user's decisions.** If the user named a tool or technology themselves, it stays. Add none of your own.
- **Say what to do.** Positive instructions work better than lists of prohibitions, and each line should change what Claude Code does.
- **Name models by alias.** Write `opus`, `sonnet` and `haiku`, never version numbers, so prompts don't go stale.
- **Leave out filler.** Skip role-play ("you are a senior engineer"), praise, all-caps emphasis, and generic lines like "write clean code", "follow best practices", "think hard", "don't be lazy" or "loop until done". Current models carry an agreed task through without them, and these lines cause over-work. Effort settings control thinking; a check to pass and `/goal` control completion.

## Step 5: Deliver

**Small:** give these, in this order.

1. **The prompt** in one fenced code block so it copies cleanly. If the prompt contains its own code fences, wrap it in four backticks.
2. **Assumptions:** a short list of anything you chose for the user, stated as choices they can change, not as open questions. Omit it if there are none.
3. **Running it:** a few lines, tailored to the job, including which folder to start in. Model and effort: a tweak or small feature runs well on `claude --model sonnet`; a bug in code the user didn't write, or anything subtle, on `claude --model opus --effort high`. New sessions in the terminal start in auto mode, so it can work through without asking before each command; tell the user to check that the mode shows auto (Shift+Tab cycles it).
4. **Optional ideas:** at most two extras you left out of scope. Omit them if nothing stands out.

**Medium and Large:** follow the delivery list in the reference file.

Always write the prompt itself in English, whatever language the user writes in, unless they explicitly ask for the prompt in another language. Write everything around the prompt (questions, assumptions, running it, optional ideas) in the user's language. When the user writes in another language and the result has a user-facing interface or text, add a requirement naming the language the interface should use (by default the user's language, e.g. "The UI is in German"), along with any locale details they mentioned or that clearly follow (currency, number and date formats), because an English prompt otherwise leads Claude Code to build an English interface. Assume the user knows common technical terms, so use them without explaining the basics, and answer technical questions in as much detail as they want. Switch to plain words if they turn out to be new to this. When the user asks for changes, return the whole updated prompt so they never have to stitch pieces together.

## Example: Small

User: "my login page breaks after the session expires, make a prompt for claude code"

```
Users report that the login page breaks after their session expires. Find where sessions and token refresh are handled and trace what happens on expiry. Write a failing test that reproduces the problem, fix the root cause, then run the full test suite and confirm it passes; show the test command and its summary lines. Test in the background only: no windows, no control of my mouse or keyboard, no computer use, no headed browser or visible simulator. If a check can't be done that way, ask me before running it. Never connect to my servers or run anything on them, over SSH or any other way; give me the exact commands to run myself instead. Commit the change with a clear message, and make sure it adds no secrets, credentials or personal data.
```

Running it: start Claude Code in the project folder with `claude --model opus --effort high`, since this is a bug in existing code, and paste the prompt.
