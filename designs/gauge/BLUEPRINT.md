# Gauge

Machined plates on a coloured cabinet, with clean white meters, counters and switches you want to press. One glance at a needle tells you if things are fine.

- **Fits:** live values and small machines: home, energy, devices, printers, weather, training, meters, timers, converters; menu bar panels, widgets, watch apps.
- **Doesn't fit:** feeds, text-heavy apps, photo-led apps, tables with many rows.
- **Why it works:** a needle shows value, range and limit in one shape, so nobody has to read. Hi-fi and car instruments solved this long ago: one light source, one needle colour, controls with real travel. The rest stays plain, which keeps it retro without becoming a costume.

Exact values are in `tokens.css`; use them unchanged. `reference.html` shows every component built, with seven screens marked `<!-- screen: desktop | panel | cabinet | phone | night | small | rules -->`. Look at it through screenshots and grep the parts you need instead of reading it whole.

## Fixed

**Cabinet:** one solid colour per app fills the background, with three large tonal circles growing from one corner (white at about 5 %). Petrol `#2E6470`, rust `#8C3B26`, moss `#5C6B3C`, plum `#6A4A5E`, steel `#8E979B` or graphite `#3A4045`; at night a very dark version of it (graphite: `#121416`). Never text on the cabinet.

**Plates:** everything sits on metal plates, radius 14, 8 px apart, 16 px inside, light top edge, soft shadow straight down. 3 equal columns on phone and panel (328 px wide), 12 on desktop. The first plate is the header: lamp, state in words, one detail line, one or two keys.

**Colour:** orange `#E4501B` is the live value (needle, pointer, current chart column, last counter drum) and the one go key. Green `#17A45C` is on, or a target zone. Red `#CF2E17` marks limits on scales and means down. A muted apricot (`--amber`, `#F4C08C` to `#EBAE76`, darker at night) fills the plate around a gauge once its value passes the limit, while the face stays white; nothing else may be amber. Text and labels stay neutral.

**Type:** Barlow Semi Condensed 600 for numbers and titles (20 titles, 24 values, 36 to 42 for the main value), Barlow 500 and 600 for text: 15, labels 13, never smaller. Tabular digits. Both in `fonts/`.

**Meter window:** three nested shapes. Outside, a raised bezel, 2.5 px wide, radius 12, only a shade off its plate (`#E4E7E9` to `#D3D8DB` by day, `#4A4E52` to `#383C3F` at night), never white or chrome, with a 1 px light edge at the top that fades out halfway down and a soft shadow under it. Inside it a 1.5 px dark frame, radius 9.5. Then the glass, radius 8, clearly shaded from the top edge. The bezel never gets thinner in the corners, and 3 px of plate stay visible around it. Tuner windows have the same bezel, and so does the round dial, there 5.5 px wide. The face is neutral white by day and near black at night, never cream or yellow. Fine scale, stronger marks at start, middle and end, red limit band, orange needle with a soft shadow, domed metal cap over the pivot, light at the top and darker below (`#9A9DA0` to `#6D7174` in the visible part at night, a calm dark grey, `#454B4F` to `#33393C`, by day). Value and label sit below on the plate. Numbers on the scale only where they end up at 13 px or more.

**Which part for what**
- Small meter: a value with a range. Three to five per screen
- Large round dial: the one main value, at most one per screen
- Counter with rolling black drums: totals; the last drum is orange if it counts tenths, with a point before it. Zeros in front are dimmed. Compact drums (21 x 28) where the counter shares a plate with other values
- Tuner scale: a lit window with ticks and one pointer, for time, progress, or picking from a range. For fixed steps the scale moves under the pointer
- Segment chart: columns of small blocks over faint unlit ones, for history. The current column is orange
- Lamp windows: how many of a few things are on
- Latch key: real things you switch on and off. Pressed once it stays down and lights up
- Keys: actions and choices. A chosen key stays down. Fields are recessed

**Latch key:** a metal push switch in a black well, 56 x 50, in rows 52 x 46. White cap that nearly fills the well, with 2 px of black frame all around that never gets thinner in the corners (well radius 12, cap and front lip 11), and a lamp slot above a shallow finger dish; the slot is grey when off and glows green when on. That slot and the black well set it apart from ordinary keys. One number drives the whole drawing: the height of the cap above the plate, +4 px off, -3 while pressed, -1 when latched, so an on key sits just below the plate and is visibly shaded even without its lamp. From it follow the position (1 px down per px of depth), the visible front wall, the width (0.25 % narrower per px, so it moves away from you), the shade the frame throws on the cap, and the shadow on the plate, which is gone once the cap is level. The front lip of the well hides everything below the plate and the back wall appears above the cap: that is what makes it look deep, so never scale or fade the cap alone. Underneath it is a native switch with a label, and the whole row is the target.

**States:** outdated or offline values lose their light: grey window and frame, grey needle, flat grey drums, empty lamp outlines, never amber, and the header says since when. Unknown state: the lamp is an outline with a dash. Loading: scale without a needle and a dash as value. Empty: one plate with a sentence and a key. Past a limit: amber plate, and the header says what to do. Disabled controls at 45 %.

**Motion:** needles swing 700 ms with a small overshoot and never leave the scale; while dragging they follow in 180 ms. They rise from rest once when the screen opens. Drums roll in 520 ms. Latch keys go down in 70 ms and always reach the bottom, even on a quick tap (hold at least 75 ms). Let go: switched on, the cap comes back up 2 px in 110 ms and stays; switched off, it comes all the way out in 130 ms. Ease out, never a bounce or overshoot. Keys are low and go down 2 px in 80 ms. Reduced motion: values jump to their place.

**Touch and keys:** firm haptic when a latch key catches or lets go, light tick per step on a tuner. Touch targets at least 44, however small the control looks. Arrow keys move tuners, space presses latch keys.

## Platforms

- iPhone: three columns, main keys 60 px high at the bottom. macOS menu bar: one cabinet, 352 px wide, radius 26, holds all plates with 12 px around them and 8 px between, so the plates stay 328 px wide (screens `panel` and `cabinet`). That visible cabinet edge is the bezel: a 1 px light rim, white 30 % at the top (16 % at night) fading out halfway down, a thin dark outline and one soft shadow. Never plates floating without it. Three meters in a row under the header, then a plate each for totals, lamp windows and history.
- Desktop: main dial left over two rows, meters beside it, a full-width scale or chart, switches at the bottom.
- Watch: one dial on black; a warning fills the screen in amber with one key. Widgets: up to three meters, or one plate with a counter.
- Web: `tokens.css` and the meter, latch key and counter code in `reference.html`. Native: draw meters and latch keys as vectors with the same proportions and animate the one height value with a plain ease-out, no bitmaps.

## Set per app

- Cabinet colour, and day, night or following the system
- The main value, every range and where its limit sits
- Which plates exist and their order
- Ask the user only this: which cabinet colour

## Never

- Cream or yellowed faces, amber glow behind scales
- Screws, wood, brushed metal, chrome or shiny bezels, rust, glass glare, LCD fonts
- A gauge for something without a range
- Orange as decoration, amber for anything but a passed limit
- A plate inside a plate, or shadows from more than one direction
