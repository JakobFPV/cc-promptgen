# Console

A real interface that happens to be made of text. Healthy things stay grey, so colour always means "look here".

- **Fits:** monitoring, logs, statistics, finances, game data, developer tools, small desktop utilities, real terminal apps.
- **Doesn't fit:** photo-led apps, onboarding for casual users, long reading.
- **Why it works:** dense screens stay readable when position never changes and colour is saved for exceptions (btop, lazygit, k9s). Complexity sits behind the row, not on it (Bloomberg Terminal). Keyboard first, but everything can also be clicked and tapped.

Exact values are in `tokens.css`; use them unchanged. `reference.html` shows every component built, with five screens marked `<!-- screen: web | phone | tool | term | rules -->`. Look at it through screenshots and grep the parts you need instead of reading it whole.

## Fixed

**Cell:** everything sits on a grid of 8 x 20 px (13.33 px type), on touch 9 x 24 (15 px type). Widths are whole cells, heights whole or half rows.

**Type:** Geist Mono from `fonts/`, bundled as the full file: web font services cut out the block and box characters. Two sizes only, 1x and 2x. 2x is for the few numbers that matter, at most four per screen. Hierarchy comes from brightness, weight 600 and inversion.

**Colour:** background `#000000`. Bright `#F4F6F5` for values and names, normal `#B9BFBC` for text, quiet `#868D89` for labels and healthy status. Focus `#7CB8FF` marks only where the keyboard is. Warn `#FFB454` and fail `#FF7A6B` appear only when something is wrong. Selection is inversion: bright background, black text. Symbol and word always go with a signal colour.

**Glyphs:** status `●` ok, `▲` warn, `×` fail, `○` off. History `▁▂▃▄▅▆▇█` scaled from lowest to highest value. Share `█████░░░`. Density `· ░ ▒ ▓ █`. Large charts have a bright cap and a body that fades down through the density steps; failures stand on the floor in fail colour. Stacked glyph rows use a line height of 1.275 so they touch. No icons.

**Layout:** a panel starts with a title, a quiet subtitle and a thin line, no box around it. The focused panel's line turns blue. Panels never move by themselves. Desktop: overview on top, table left, details of the selected row right, log below, command line at the bottom. Phone: what needs attention first with its fix, then the number, then rows of 48 px that open in place, tab bar at the bottom.

**Components:** keys two rows high on `#1B1E1D` with a 1 px lower edge; primary key inverted; tabs and segmented choices as inverted words; checkboxes `[×]` and `[ ]`; sliders `━━━█···`; fields on `#0D0F0E` with a bottom line; real tables with right-aligned numbers. All are native controls underneath, with labels for screen readers.

**States:** loading keeps the layout and shows `░` where values will be. Empty says so in one line with the key that helps. Errors stay on the row they belong to. Risky actions ask in place, with the consequence in words, and never in a dialog.

**Motion:** input is instant: a key inverts in the same frame and lets go in 120 ms. Changed numbers settle digit by digit in 240 ms. Log lines push up. Nothing fades or slides in. Reduced motion: values just change.

**Touch and keys:** arrows or `j` `k` move, `enter` opens, `/` goes to the command line, `esc` goes back, single letters act on the selection. Show at most four hints, the rest behind `?`. Hovering or dragging over a chart reads out that cell. Light haptic per key on phones.

**Words:** short, lower-case product names, plain sentences. Say what is wrong, since when, and what is normal: "p95 2.41 s, normally 90 ms".

## Platforms

- Web and desktop windows: `tokens.css` and the font file. Native toolkits: same cell, same font, custom-drawn controls.
- Real terminals: the 16 standard colours only, mapped to the seven above; works at 80 columns, honours `NO_COLOR`, supports the mouse. Screen `term` shows it.

## Set per app

- Focus colour
- The 2x numbers and what counts as warn or fail
- Commands and single-key actions
- Ask the user only this: which one thing should the screen answer at a glance

## Never

- Green or amber text for the look of it, scanlines, glow, flicker, boot screens
- A fake prompt, typed-out text or a blinking cursor outside a field
- Rounded corners, drop shadows, gradients, icons, a second typeface, a third size
- Colour on something healthy
