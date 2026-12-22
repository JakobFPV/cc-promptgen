# Stage

The content lights the room. Controls float above it on one sheet of frosted glass.

- **Fits:** photos, video, music, maps, travel, anything with one main picture or cover; sorting, viewing and simple forms around it.
- **Doesn't fit:** dense tables, admin panels, long reading.
- **Why it works:** one glass layer for controls only keeps content and controls apart (Apple's materials guidance). Glass is tuned for legibility, not refraction, as in professional tools (Linear). Navigation is dimmer than the work.

Exact values are in `tokens.css`; use them unchanged. `reference.html` shows every component built, with five screens marked `<!-- screen: mac | phone | form | tablet | rules -->`. Look at it through screenshots and grep the parts you need instead of reading it whole.

## Fixed

**Layers, bottom to top**
1. Light: the current content scaled over the window, blur 70, saturation 175 %, brightness 36 % (62 % where no text sits on it), plus a dark vignette. Crossfades in 520 ms when the content changes. Scale the image to about 24 x 16 px first, so the blur costs nothing.
2. Content: media, plain text, and wells (white at 9 %, radius 16) that group form rows and notes.
3. Glass: docks, tab bars, sidebars, menus and single round-cornered icon buttons. At most four glass areas on a screen, never overlapping.

**Glass:** blur 28, saturation 180 %, brightness 60 %, dark tint 40 %, 1 px rim that is bright top left and bottom right, soft light that follows the pointer. Text on it keeps 4.5:1 over the brightest possible content.

**Colour:** always dark, base `#0E0F11`. Text is white at 100, 80 or 68 %. Accent `#FF8A4C` and second accent `#FF5C8D` appear on symbols, switches and feedback, never as large fills. The primary button is white with dark text, one per screen. An action's symbol and word always go with its colour.

**Type:** system font. 34 bold screen title on tablet, 30 on phone; 22 item title; 15 to 16 text and controls; 13 details, never smaller. Tabular digits for changing numbers.

**Shape:** rounded rectangles only. Inner radius = outer radius minus the gap: dock 24, gap 7, button 17; on phones dock 30, button 23. Media 7, thumbnails 5, wells 16.

**Space:** multiples of 4. Screen edge 16 on phone, 24 on tablet and desktop. Targets at least 44 on touch, 36 on desktop.

**Components:** dock with the screen's one job, symbol plus word (plus key on desktop); segmented tabs with a sliding lens; filmstrip whose current item lifts 3 px with a white outline; wells with 52 px rows; slider whose thumb turns to glass while held; switch; selection as a white outline plus check.

**States:** loading is the blurred picture itself, no skeletons. Empty is one sentence and one white button in the middle. Errors name what happened, what is safe and what to do, in a well tinted `#2A1A12` with an accent edge. Disabled is 45 % opacity.

**Motion:** press 170 ms to 95.5 %, moves 300 ms on `cubic-bezier(.22,.9,.24,1)`, tabs with a small overshoot. Removing something shows where it went: rejected drops and tilts, favourite rises. The next item is usable at once; input never waits. Reduced motion: fades only.

**Touch and keys:** a light haptic on each decision, a success haptic when a set is finished. Every dock action has a single key on desktop.

## Platforms

- iOS and macOS 26 or later: the system's regular glass inside one glass container, shapes as above. Earlier versions: ultra-thin material with a 0.5 pt light edge.
- Web: `tokens.css` and the `.glass` rule in `reference.html`.
- Windows and other toolkits without backdrop blur: solid `#2A2B2E` with the same rim.
- Reduced transparency: solid `#2A2B2E`. Increased contrast: solid with a white outline.

## Set per app

- Accent and second accent
- What lights the room. Without pictures, a field of three dark colours taken from the app's own data (weather, mood, category)
- The one job in the dock and its keys
- Ask the user only if the app has no obvious main picture: what should light the room

## Never

- Glass on glass, or glass on lists, cards and backgrounds
- Capsules, decorative gradients, coloured button fills in the dock
- Text directly on a photo
- A second white button on the same screen
