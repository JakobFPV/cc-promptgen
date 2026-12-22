<h1 align="center">code-prompt-writer</h1>

<p align="center"><b>Rough idea in, ready-to-paste Claude Code prompt out.</b><br>A Claude skill that plans the work, so Claude Code can build it.</p>

Tell it "a little app to track when I last watered my plants" and you get a complete prompt: what to build, how to check it, what to leave out, and how to run it.

## What you get

| Job | Prompt |
|---|---|
| **Small:** a bug or a tweak | A few plain sentences with a clear way to prove the fix |
| **Medium and large:** a feature or a whole app | Two phases: Opus designs everything in `DESIGN.md`, then Sonnet builds it in a fresh session under a `/goal` |

- **Design first.** Anything with an interface starts with three different mockups. You pick one before any app code is written.
- **Real questions.** Claude Code asks you about decisions that matter, with options and a recommendation, and settles small things itself.
- **Efficient testing.** Fast tests run while working. The simulator, browser and full test suite run once per build step, with all fixes made together.
- **Proof, not promises.** Every requirement is numbered and has to be shown working before the build counts as done.

## Install

**Claude Code**

```
/plugin marketplace add JakobFPV/code-prompt-writer
/plugin install code-prompt-writer@jakobfpv
```

**Claude on the web or desktop:** download this repository as a ZIP (*Code → Download ZIP*) and unpack it. Zip the folder `skills/code-prompt-writer` and upload that ZIP as a skill in Claude's settings.

## Use

Describe your idea and ask for a prompt, or call the skill directly:

```
/code-prompt-writer:code-prompt-writer an app that sorts my photos by swiping
```

Paste the result into Claude Code in your project folder.

## Built-in rules

Two rules go into every prompt unless you say otherwise for a project:

1. **Private and publish-safe.** New projects go into a private GitHub repository, with no secrets or personal data in the files or their history.
2. **Your servers are yours.** Claude Code never connects to them. It gives you the commands to run instead.

To change them for good, fork the repository and edit the "Standing rule" sections in [`SKILL.md`](skills/code-prompt-writer/SKILL.md) and the "Standard blocks" in [`medium-large.md`](skills/code-prompt-writer/references/medium-large.md).

## Safety

- The skill is two Markdown files. It has no scripts, hooks, MCP servers or dependencies, and it collects no data.
- It only writes a prompt. Nothing gets built until you paste that prompt into Claude Code yourself, so read it first.
- The prompts it writes do ask Claude Code to create files, run commands, commit and push to your GitHub. Your Claude Code permission settings still apply.

Found a problem? Open an issue, but leave out secrets and personal data.

## Work on it

```bash
git clone https://github.com/JakobFPV/code-prompt-writer.git
cd code-prompt-writer
claude --plugin-dir .          # try your local version
claude plugin validate .       # check the manifests and the skill
```

Pull requests are welcome.

## License

[MIT](LICENSE). Not made or endorsed by Anthropic.
