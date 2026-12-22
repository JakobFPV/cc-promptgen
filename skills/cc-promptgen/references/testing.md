# Background testing

Read this before writing any Medium or Large prompt, and for a Small one whose check needs a screen (simulator, browser, desktop app). It holds the standing Testing block, the settings that back it up, and one recipe per kind of project.

Two problems it solves: tests that take over the user's screen and mouse, and tests that keep the machine busy for hours. Both have the same cure. Prove most things with tests that need no screen, run the few that do in a headless one, and run those rarely.

## The Testing block (Medium and Large)

Under Requirements, as its own `### Testing` block, word for word, followed by the recipe lines that fit the job. It also ends up in `DESIGN.md`.

```
### Testing
- In every phase, test in the background only. Never open a window, control my mouse or keyboard, bring an app to the front or use my own browser. That rules out computer use, headed browsers, a visible simulator, AppleScript, and launching or UI-testing a desktop app on this machine
- If a check can't run in the background, don't start it. Finish everything else, then ask me once with the AskUserQuestion tool: what each such check is, why nothing in the background covers it, and how long it needs my screen. Offer three options: I do it myself from your steps, you take over now, or we skip it. Only a clear yes from me allows it, and only for those checks
- Keep this machine usable: one simulator, browser or heavy build at a time, at most two test workers, heavy commands started with `nice`. Shut down everything you started when its check is done
- [The recipe lines for this job]
```

## Recipes

Put in only the lines for the platforms the job clearly involves. If the platform is still open, leave the recipe out and have Phase 1 decide "how each check runs in the background". Recipes are the one place where a prompt names test tools, because they carry this standing rule. If the user's project already has test tools, those stay.

**iPhone or iPad app**

```
- Test logic without a simulator: keep it in a local Swift package that also builds for macOS, and run `swift test`
- For screens, boot one simulator with `xcrun simctl boot` and never open Simulator or Device Hub. Build once with `xcodebuild build-for-testing`, then use `test-without-building` with `-only-testing` and `-parallel-testing-enabled NO`. Take screenshots with `xcrun simctl io`. Tap through flows with `axe` if it is installed, otherwise with an XCUITest on that simulator. If taps do nothing, restart the simulator
- If you have the Claude desktop app's own simulator tools, use those instead. Their pane inside Claude is fine, because it leaves my screen and mouse alone
```

Existing app whose logic isn't in a package: replace the first line with "Run logic tests with `-only-testing` on the one simulator", and offer the package as an optional idea, because it restructures the project. XCUITest is fine for iPhone apps: its taps happen inside the simulator. For a Mac app it moves the real mouse.

**Web app**

```
- Test logic and components without a browser. For flows and screenshots use a headless browser, with test reports set to never open by themselves. If you use Playwright, use its test runner or `playwright-cli`, not its MCP server, which opens a visible browser by default
- Check behaviour by reading the page's text and structure. Take screenshots only to judge how it looks
```

**3D, WebGL or map in the browser** (add to the web lines)

```
- Headless browsers can fall back to drawing 3D on the CPU, which is slow and heats the machine. Launch it with GPU rendering, confirm the reported renderer isn't SwiftShader, and screenshot single frames from fixed camera positions instead of letting the scene run
```

**Mac app, menu bar tool or desktop widget**

```
- Test logic without launching the app, and render views to image files off screen to check how they look. Anything that needs the running app goes on the list of checks you ask me about, unless a headless macOS virtual machine is already set up for it
```

**Windows tool developed on a Mac**

```
- Keep logic separate from Windows-only code so its tests run here, and check that the Windows target compiles. What needs a real Windows desktop goes on the list you ask me about, as steps I can follow on my PC
```

**Backend or self-hosted app**

```
- Test against a throwaway database on a free local port. Start the full container setup only for the final check, and take it down afterwards
```

**Command-line tool, script, Claude skill or status line:** no recipe needed. Run it on sample input and compare the output.

## The three tiers

The template's testing bullet uses these, and Phase 1 sorts every check into one of them:

| Tier | When | What | Should take |
|---|---|---|---|
| Fast | After each change | Tests for the touched code, no simulator or browser | Seconds |
| Step | End of a build step | Build, all fast tests, one background check of the screens this step changed | A few minutes at most |
| Final | Once, when everything is built | Everything, including every Verify check | However long it takes |

A step that changes no screen starts no simulator or browser.

## Settings that back it up

The prompt text steers Claude Code, and these rules in `.claude/settings.json` catch it when it tries anyway. Ask rules prompt the user in auto mode too. Phase 2 sets them up:

- Ask: `Bash(open *)`, `Bash(osascript *)`, `Bash(cliclick *)`, `Bash(screencapture *)`, `Bash(* --headed*)`, `mcp__computer-use__request_access`
- Deny: `mcp__claude-in-chrome__*`

They are a safety net, not a wall: a command hidden inside a script isn't matched, which is why the Testing block has to be in the prompt as well.
