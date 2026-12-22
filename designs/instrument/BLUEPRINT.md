# Instrument

A small machine for one job. Each setting owns a colour, and its control and its result share it.

- **Fits:** timers, calculators, converters, trackers, remote controls, widgets and watch apps: a few inputs, one result.
- **Doesn't fit:** feeds, text-heavy apps, more than four settings that matter at once.
- **Why it works:** colour is a wire between control and value, so labels are hardly needed (Teenage Engineering OP-1). Everything else stays achromatic, and one colour marks the key that matters (Braun). Controls answer like objects, with travel, steps and stops ((Not Boring) apps).

Exact values are in `tokens.css`; use them unchanged. `reference.html` shows every component built, with five screens marked `<!-- screen: phone | desktop | small | night | rules -->`. Look at it through screenshots and grep the parts you need instead of reading it whole.

## Fixed

**Layout:** a dark display on top that only shows results, settings in the middle, keys at the bottom under the thumb. Controls sit in the order in which the result reads. Every change shows in the display in the same frame.

**Colour:** housing `#DCDFE1`, keys `#F4F5F6`, display `#141618`, text `#16181A` and `#4B5055`. Night housing `#1C1E20`. Four setting colours, each as a pair: on the housing / on the display.

| | Housing | Display | Use |
|---|---|---|---|
| Orange | `#E8481C` | `#FF6F43` | main result, go key |
| Blue | `#1D5FD0` | `#74ABFF` | setting |
| Yellow | `#E9A800` | `#FFC73F` | setting |
| Green | `#1C8757` | `#55D59C` | setting |

On the housing colour appears only as a dot, a dial marker or the go key, always next to a label. Coloured text exists only on the display. When one setting needs all attention, its display colour fills the whole small screen, with dark text.

**Type:** Schibsted Grotesk from `fonts/`. One huge result, 84 to 118 px, weight 500, letter spacing -4.5 %. Values 20 to 30, text 15 to 17, details 13. Tabular digits, but points and colons keep their natural width.

**Shape:** display radius 22, modules 20, keys 13. Dials are true circles. One light from above: every shadow falls straight down.

**Components**
- Key: at least 46 px high, 3 px travel, lighter top edge, darker lower edge. A chosen key stays down and shows a short bar. One orange go key per screen; its label says what happens next (Start, Pause, Continue).
- Dial: flat cap with a coloured marker, ticks around it, the current tick darker. Plus and minus keys next to it for exact steps.
- Module: a dial or slider with its name, dot and value, framed by a thin line.
- Share bar: the result split into its setting colours, in the order of the controls.
- List rows are wide keys with the result on the right. Fields are recessed.

**States:** empty is one sentence and the go key. Loading: the display shows the last result dimmed. Impossible values can't be set, the dial has a hard stop. Errors appear in the display in words.

**Motion:** keys go down in 40 ms and come up in 140 ms. Dials follow the finger 1:1 without easing and snap to steps. Bars follow within 90 ms. Reduced motion keeps 1:1 movement and drops the rest.

**Touch and keys:** one light tick per dial step, a firmer one at the stop and on go. Scroll wheel, arrow keys and plus and minus do what the dial does. Sound is off unless asked for.

## Platforms

- Phone: one large dial, keys above it choose what it changes. Tablet and desktop: one module per setting, side by side.
- Watch: result, progress and at most two settings on black. Widgets: the display, or a housing tile with one go key.
- iOS and watchOS: selection haptics for steps, impact for go; the crown turns the dial.
- Web: `tokens.css` and the dial code at the end of `reference.html`.

## Set per app

- Which settings exist, up to four, and their colours
- The main result and its unit
- Dial, slider or steps: dials for ranges, steps for fewer than eight values
- Ask the user only this: day, night or both

## Never

- Screws, brushed metal, leather, wood, LCD fonts
- One colour for two meanings, or coloured text on the housing
- Dials for text, dates or long lists
- Shadows from several directions, glow, gradients beyond the key's own shading
