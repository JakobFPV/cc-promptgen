# Gauge

Machined plates on a coloured cabinet, with clean white meters, counters and switches you want to press. One glance at a needle tells you if things are fine.

- **Fits:** live values and small machines: home, energy, devices, printers, weather, training, meters, timers, converters; menu bar panels, widgets, watch apps.
- **Doesn't fit:** feeds, text-heavy apps, photo-led apps, tables with many rows.
- **Why it works:** a needle shows value, range and limit in one shape, so nobody has to read. Hi-fi and car instruments solved this long ago: one light source, one needle colour, controls with real travel. The rest stays plain, which keeps it retro without becoming a costume.

Exact values are in `tokens.css`; use them unchanged. `reference.html` shows every component built, with six screens marked `<!-- screen: desktop | panel | phone | night | small | rules -->`. Look at it through screenshots and grep the parts you need instead of reading it whole.

## Fixed

**Cabinet:** one solid colour per app fills the background, with three large tonal circles growing from one corner (white at about 5 %). Petrol `#2E6470`, rust `#8C3B26`, moss `#5C6B3C`, plum `#6A4A5E` or steel `#8E979B`; at night a very dark version of it. Never text on the cabinet.

**Plates:** everything sits on metal plates, radius 14, 8 px apart, 16 px inside, light top edge, soft shadow straight down. 3 equal columns on phone and panel (328 px wide), 12 on desktop. The first plate is the header: lamp, state in words, one detail line, one or two keys.

**Colour:** orange `#E4501B` is the live value (needle, pointer, current chart column, last counter drum) and the one go key. Green `#17A45C` is on, or a target zone. Red `#CF2E17` marks limits on scales and means down. A muted apricot (`--amber`, `#F4C08C` to `#EBAE76`, darker at night) fills the plate around a gauge once its value passes the limit, while the face stays white; nothing else may be amber. Text and labels stay neutral.

**Type:** Barlow Semi Condensed 600 for numbers and titles (20 titles, 24 values, 36 to 42 for the main value), Barlow 500 and 600 for text: 15, labels 13, never smaller. Tabular digits. Both in `fonts/`.

**Meter window:** recessed 8 px radius window with a thin dark frame and inner shadow. The face is neutral white by day and near black at night, never cream or yellow. Fine scale, stronger marks at start, middle and end, red limit band, orange needle with a soft shadow, black cover over the pivot. Value and label sit below on the plate. Numbers on the scale only where they end up at 13 px or more.

**Which part for what**
- Small meter: a value with a range. Three to five per screen
- Large round dial with a chrome ring: the one main value, at most one per screen
- Counter with rolling black drums: totals; the last drum is orange if it counts tenths
- Tuner scale: a lit window with ticks and one pointer, for time, progress, or picking from a range. For fixed steps the scale moves under the pointer
- Segment chart: columns of small blocks over faint unlit ones, for history. The current column is orange
- Lamp windows: how many of a few things are on
- Rocker: real things you switch on and off
- Keys: actions and choices. A chosen key stays down. Fields are recessed

**Rocker:** upright, 46 x 72, in rows 40 x 56, in a dark frame. The cap is two flat faces that meet in the middle, white by day and grey at night, the same colour on and off. On: the top face lies flat, shaded by the frame, and the bottom face tilts about 15 degrees towards you, so it is slightly wider and brighter towards its lower edge. The cap always stays inside its frame. Off: the top face tilts towards you and is darker, because it looks down. Edges are soft: rounded corners, blurred highlights, no hard lines. Never draw a side wall, it can't be seen from the front. The I mark is a small lamp that glows green when on, O is a ring. Underneath it is a native switch with a label, and the whole row is the target.

**States:** outdated or offline values lose their light: grey window, grey needle, no lamps, and the header says since when. Loading: scale without a needle and a dash as value. Empty: one plate with a sentence and a key. Past a limit: amber plate, and the header says what to do. Disabled controls at 45 %.

**Motion:** needles swing 700 ms with a small overshoot and never leave the scale; while dragging they follow in 180 ms. They rise from rest once when the screen opens. Drums roll in 520 ms. Rockers give way a little under the finger, then snap over in 150 ms on release. Keys are low and go down 2 px in 80 ms. Reduced motion: values jump to their place.

**Touch and keys:** firm haptic when a rocker snaps, light tick per step on a tuner. Touch targets at least 44, however small the control looks. Arrow keys move tuners, space flips rockers.

## Platforms

- iPhone: three columns, main keys 60 px high at the bottom. macOS menu bar: a 328 px panel of separate plates without a window behind it.
- Desktop: main dial left over two rows, meters beside it, a full-width scale or chart, switches at the bottom.
- Watch: one dial on black; a warning fills the screen in amber with one key. Widgets: up to three meters, or one plate with a counter.
- Web: `tokens.css` and the meter, rocker and counter code in `reference.html`. Native: draw meters and rockers as vectors with the same proportions, no bitmaps.

## Set per app

- Cabinet colour, and day, night or following the system
- The main value, every range and where its limit sits
- Which plates exist and their order
- Ask the user only this: which cabinet colour

## Never

- Cream or yellowed faces, amber glow behind scales
- Screws, wood, brushed metal, rust, glass glare, LCD fonts
- A gauge for something without a range
- Orange as decoration, amber for anything but a passed limit
- A plate inside a plate, or shadows from more than one direction
