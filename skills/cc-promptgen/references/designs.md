# Design templates

Read this for a new interface, before asking the user about its look. It holds the choice to offer and the lines that go into the prompt. The templates themselves live in the repository under `designs/`. Claude Code fetches the chosen one, so never read them here or paste them into a prompt.

## The choice

| Template | Look | Fits |
|---|---|---|
| `stage` | Dark, frosted glass controls floating over the content, which lights the room | Photos, video, music, maps, anything with one main picture |
| `console` | Black, monospaced text with character charts, dense but calm, fully clickable | Monitoring, logs, statistics, finances, game data, developer and desktop tools, full-screen terminal apps |
| `gauge` | Clean retro: metal plates on a coloured cabinet, white needle meters, rolling counters, 3D switches | Home, energy, devices, live values, meters, timers, converters, menu bar panels, widgets, watch apps |

Ask one question with the question tool: "Which look should it have?" Offer four options, each with half a sentence on what it would mean for this app: the best-fitting template first as your recommendation, then the other two, then "Three new directions" (Claude Code designs three mockups to pick from). The user can always type a look of their own instead. If more templates exist one day, offer the three that fit best.

Skip the question if the user already named a template, a look or apps they admire, if the project has an established look, or if nothing is visible. If they want it fast, take the best-fitting template and list it under Assumptions.

## What goes into the prompt

**Three new directions:** the Visual concept block from `medium-large.md`, unchanged.

**A look of their own:** the same block, with its second bullet starting "Build two directions inside this look: [the user's words]."

**A template:** this block in place of the Visual concept block, with the template's name in both places:

```
- The look is decided: the `stage` design template. Fetch it with `d=$(mktemp -d) && gh api repos/JakobFPV/cc-promptgen/tarball | tar xz -C "$d" && mkdir -p design && cp -R "$d"/*/designs/stage design/template`. If that fails, stop and tell me.
  - `design/template/BLUEPRINT.md` is binding, so read all of it. `design/template/reference.html` shows it built: look at headless screenshots, and open only the parts of its source you need.
  - Decide the points under "Set per app" yourself, and ask me only the one question it marks.
  - Build one HTML mockup in `design/` with the key screens at phone and desktop size, realistic, fictional content, and their empty, loading and error states. Improve it from its own headless screenshots, then get my OK.
```

Name the sizes the app really runs at, if they aren't phone and desktop. Then change three more lines:

- In the `DESIGN.md` list, the "approved look" line becomes: "The look: point to `design/template/` instead of copying it, and write down only what this app sets or changes"
- Under Verify, after the screenshot comparison, add: "Every colour, size, radius and duration in the interface comes from the template or is listed in `DESIGN.md`, and nothing on the template's Never list appears"
- In the goal, name that check too: "the interface using only the template's values, with nothing from its Never list"

In Running it, the user reviews one mockup instead of picking from three.

**Small jobs** in a project that has `design/template/`: add "Follow `design/template/BLUEPRINT.md`."
