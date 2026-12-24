<h1 align="center">cc-promptgen</h1>

<p align="center"><b>Rough idea in, ready-to-paste Claude Code prompt out.</b><br>A Claude skill that plans the work, so Claude Code can build it.</p>

Tell it "a little app to track when I last watered my plants" and you get a complete prompt: what to build, how to check it, what to leave out, and how to run it.

## What you get

| Job | Prompt |
|---|---|
| **Small:** a bug or a tweak | A few plain sentences with a clear way to prove the fix |
| **Medium and large:** a feature or a whole app | Two phases: Opus designs everything in `DESIGN.md`, then Sonnet builds it in a fresh session under a `/goal` |

- **Design first.** Pick a ready-made design template, describe a look of your own, or let Claude Code mock up three directions. You approve the look before any app code is written.
- **Real questions.** Claude Code asks you about decisions that matter, with options and a recommendation, and settles small things itself.
- **Efficient testing.** Fast tests run while working. Slow checks run once per build step, in the background, so your screen and mouse stay yours.
- **Proof, not promises.** Every requirement is numbered and has to be shown working before the build counts as done.

## Design templates

| Template | Look | Fits |
|---|---|---|
| [`stage`](designs/stage/BLUEPRINT.md) | Frosted glass over content that lights the room | Photos, video, music, maps |
| [`console`](designs/console/BLUEPRINT.md) | Black, monospaced, dense, fully clickable | Monitoring, logs, data, tools, terminal apps |
| [`gauge`](designs/gauge/BLUEPRINT.md) | Clean retro: metal plates, white needle meters, counters, 3D switches | Home, energy, devices, live values, timers, menu bar panels, widgets |

Each folder holds the rules (`BLUEPRINT.md`), the values (`tokens.css`) and a live example with several screens (`reference.html`, open it in a browser). The prompt only names the template. Claude Code fetches the folder into your project with the GitHub command-line tool, so the prompt stays short.

**Add your own:** copy a folder, keep the headings of its `BLUEPRINT.md`, and add a row to the table in [`designs.md`](skills/cc-promptgen/references/designs.md).

## Install

**Claude Code**

```
/plugin marketplace add JakobFPV/cc-promptgen
/plugin install cc-promptgen@jakobfpv
```

**For the design templates:** install the [GitHub command-line tool](https://cli.github.com) and log in once with `gh auth login`. Claude Code uses it to fetch the template you pick, and to create the private repository for a new project.

**Claude on the web or desktop:** download this repository as a ZIP (*Code → Download ZIP*) and unpack it. Zip the folder `skills/cc-promptgen` and upload that ZIP as a skill in Claude's settings.

## Use

Describe your idea and ask for a prompt, or call the skill directly:

```
/cc-promptgen:cc-promptgen an app that sorts my photos by swiping
```

Paste the result into Claude Code in your project folder.

## Built-in rules

Three rules go into every prompt unless you say otherwise for a project:

1. **Private and publish-safe.** New projects go into a private GitHub repository, with no secrets or personal data in the files or their history.
2. **Your servers are yours.** Claude Code never connects to them. It gives you the commands to run instead.
3. **Your screen is yours.** Tests run in the background, with no windows and no control of your mouse or keyboard.

To change them for good, fork the repository and edit the "Standing rule" sections in [`SKILL.md`](skills/cc-promptgen/SKILL.md) and the "Standard blocks" in [`medium-large.md`](skills/cc-promptgen/references/medium-large.md).

## Safety

- The skill itself is Markdown files. It has no scripts, hooks, MCP servers or dependencies, and it collects no data.
- It only writes a prompt. Nothing gets built until you paste that prompt into Claude Code yourself, so read it first.
- The prompts it writes do ask Claude Code to create files, run commands, commit and push to your GitHub. Your Claude Code permission settings still apply.

Found a problem? Open an issue, but leave out secrets and personal data.

## Work on it

```bash
git clone https://github.com/JakobFPV/cc-promptgen.git
cd cc-promptgen
claude --plugin-dir .          # try your local version
claude plugin validate .       # check the manifests and the skill
```

Pull requests are welcome.

## License

[MIT](LICENSE). The fonts in `designs/` are under the SIL Open Font License, included next to them. Not made or endorsed by Anthropic.
