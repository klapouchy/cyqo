---
name: cyqo
description: A receiver tuned to a road. Braun hi-fi panel for riding real GPX routes indoors.
colors:
  rider-yellow: "#f2c200"
  rider-yellow-edge: "#c39b00"
  rider-yellow-hover: "#ffd31f"
  rider-yellow-pressed: "#dcb100"
  ink-on-yellow: "#161717"
  body: "#e5e7e5"
  face: "#f2f4f2"
  face-recess: "#dbdedb"
  well: "#dde0dd"
  key: "#fbfcfb"
  key-edge: "#aab0ab"
  hairline: "#c2c6c2"
  ink: "#161717"
  legend: "#565a57"
  stop-red: "#c5281c"
  lamp-off: "#9ea39f"
  lamp-on: "#1c8a48"
  lamp-busy: "#d99a00"
  lamp-alarm: "#d93426"
  body-anthracite: "#131414"
  face-anthracite: "#202222"
  face-recess-anthracite: "#2b2e2e"
  well-anthracite: "#1a1c1c"
  key-anthracite: "#2c2f2f"
  key-edge-anthracite: "#50544f"
  hairline-anthracite: "#3b3e3e"
  ink-anthracite: "#efeeea"
  legend-anthracite: "#a2a4a0"
  stop-red-anthracite: "#ff7468"
  lamp-off-anthracite: "#636663"
  lamp-on-anthracite: "#3fb56c"
  glass: "#0f1011"
  glass-anthracite: "#090a0a"
  glass-hairline: "#2d3032"
  glass-ink: "#f1f3f1"
  glass-legend: "#9a9e9b"
  glass-on-target: "#4cc47a"
  glass-over: "#ff6557"
  glass-under: "#74b0f2"
  road-descent: "#7f9db1"
  road-flat: "#a3a9a5"
  road-rise: "#cdbb8e"
  road-climb: "#e6a955"
  road-steep: "#ec8742"
  road-severe: "#e85f43"
  road-wall: "#ea648d"
typography:
  display:
    fontFamily: "\"Helvetica Neue\", Helvetica, \"Nimbus Sans\", \"Liberation Sans\", Arial, sans-serif"
    fontSize: "min(54cqh, 30cqw)"
    fontWeight: 500
    lineHeight: 0.84
    letterSpacing: "-0.04em"
    fontFeature: "tabular-nums"
  display-secondary:
    fontFamily: "\"Helvetica Neue\", Helvetica, \"Nimbus Sans\", \"Liberation Sans\", Arial, sans-serif"
    fontSize: "min(58cqh, 27cqw)"
    fontWeight: 500
    lineHeight: 0.9
    letterSpacing: "-0.03em"
    fontFeature: "tabular-nums"
  headline:
    fontFamily: "\"Helvetica Neue\", Helvetica, \"Nimbus Sans\", \"Liberation Sans\", Arial, sans-serif"
    fontSize: "2.25rem"
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: "-0.015em"
  title:
    fontFamily: "\"Helvetica Neue\", Helvetica, \"Nimbus Sans\", \"Liberation Sans\", Arial, sans-serif"
    fontSize: "1.375rem"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "-0.015em"
  subtitle:
    fontFamily: "\"Helvetica Neue\", Helvetica, \"Nimbus Sans\", \"Liberation Sans\", Arial, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: "-0.015em"
  figure:
    fontFamily: "\"Helvetica Neue\", Helvetica, \"Nimbus Sans\", \"Liberation Sans\", Arial, sans-serif"
    fontSize: "1.625rem"
    fontWeight: 500
    lineHeight: 1.1
    fontFeature: "tabular-nums"
  cue:
    fontFamily: "\"Helvetica Neue\", Helvetica, \"Nimbus Sans\", \"Liberation Sans\", Arial, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 500
    lineHeight: 1.25
  body:
    fontFamily: "\"Helvetica Neue\", Helvetica, \"Nimbus Sans\", \"Liberation Sans\", Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
    fontFeature: "tabular-nums"
  key:
    fontFamily: "\"Helvetica Neue\", Helvetica, \"Nimbus Sans\", \"Liberation Sans\", Arial, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 500
    letterSpacing: "0.01em"
  label:
    fontFamily: "\"Helvetica Neue\", Helvetica, \"Nimbus Sans\", \"Liberation Sans\", Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "0.03em"
rounded:
  chip: "1px"
  r1: "2px"
  r2: "6px"
  lamp: "50%"
spacing:
  s1: "4px"
  s2: "8px"
  s3: "12px"
  s4: "16px"
  s5: "24px"
  s6: "32px"
  s7: "48px"
  pad: "max(2vw, 16px)"
components:
  key:
    backgroundColor: "{colors.key}"
    textColor: "{colors.ink}"
    typography: "{typography.key}"
    rounded: "{rounded.r1}"
    padding: "0 16px"
    height: "48px"
  key-hover:
    backgroundColor: "{colors.face-recess}"
  key-small:
    backgroundColor: "{colors.key}"
    textColor: "{colors.ink}"
    rounded: "{rounded.r1}"
    padding: "0 12px"
    height: "44px"
  key-go:
    backgroundColor: "{colors.rider-yellow}"
    textColor: "{colors.ink-on-yellow}"
    typography: "{typography.key}"
    rounded: "{rounded.r1}"
    padding: "0 16px"
    height: "48px"
  key-go-hover:
    backgroundColor: "{colors.rider-yellow-hover}"
  key-go-active:
    backgroundColor: "{colors.rider-yellow-pressed}"
  key-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.r1}"
    padding: "0 16px"
    height: "48px"
  key-ghost-hover:
    backgroundColor: "{colors.face}"
  key-stop:
    backgroundColor: "{colors.key}"
    textColor: "{colors.stop-red}"
    rounded: "{rounded.r1}"
    padding: "0 16px"
    height: "48px"
  key-disabled:
    backgroundColor: "{colors.face-recess}"
    textColor: "{colors.legend}"
  key-main:
    backgroundColor: "{colors.key}"
    textColor: "{colors.ink}"
    rounded: "{rounded.r1}"
    height: "64px"
    width: "220px"
  field:
    backgroundColor: "{colors.well}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.r1}"
    padding: "0 12px"
    height: "48px"
  selector-bank:
    backgroundColor: "{colors.key}"
    textColor: "{colors.legend}"
    typography: "{typography.key}"
    rounded: "{rounded.r1}"
    padding: "0 16px"
    height: "44px"
  selector-bank-on:
    backgroundColor: "{colors.face-recess}"
    textColor: "{colors.ink}"
  selector-bank-disabled:
    textColor: "{colors.lamp-off}"
  glass:
    backgroundColor: "{colors.glass}"
    textColor: "{colors.glass-ink}"
    rounded: "{rounded.r2}"
  fascia:
    backgroundColor: "{colors.face}"
    textColor: "{colors.ink}"
    rounded: "{rounded.r2}"
    padding: "12px 16px"
  notice:
    backgroundColor: "{colors.face}"
    textColor: "{colors.ink}"
    rounded: "{rounded.r1}"
    padding: "12px 16px"
  dialog:
    backgroundColor: "{colors.face}"
    textColor: "{colors.ink}"
    rounded: "{rounded.r2}"
    padding: "24px"
  toast:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.body}"
    rounded: "{rounded.r1}"
    padding: "12px 16px"
---

# Design System: cyqo

## Overview

**Creative North Star: "The Receiver Tuned to a Road"**

cyqo is built as a Braun hi-fi panel, the direction the owner pinned as "as if Dieter Rams designed it". The app is a lacquered instrument body in two finishes, off-white and anthracite, and every live signal sits behind one black glass window that is the same in both. The rider is the pointer on the scale: holding target power is holding the yellow needle on centre. Everything outside the glass is fascia: flat keys, recessed fields, round lamps, lowercase legends, hairline dividers.

The system is quiet so the reading can be loud. There is one typeface, one numeral weight, no shadow, no gradient fill, no icon set and no decorative colour. Hue appears only when it means something, and each hue means one thing. Density follows the instrument: the glass is tiled edge to edge in cells separated by 1px engraved lines; the body around it is sparse, with content held to a readable measure.

The screen is read from a phone on the bars up to a TV across the room, mid-effort. Legibility at distance is a product requirement, so the ride view takes the whole viewport while riding and its numerals size from their own cell.

**Key Characteristics:**
- One black glass window carries every live signal, in both finishes.
- Colour is code: yellow is the rider, green is on, red is stop or over, blue is under.
- Platform grotesque, numerals at one weight (500), legends lowercase.
- Flat throughout: 1px borders and tonal steps, no shadows.
- Round means lamp (state); square means road (gradient).
- The ride view owns the viewport; numerals scale in container units.

## Colors

A neutral, faintly green-grey body in two finishes, one near-black glass, and four signal hues that are never used for decoration.

### Primary
- **Rider Yellow** (`rider-yellow`, edged with `rider-yellow-edge`): the rider and the rider's next action. On the glass it is the centre-tune needle, the "you" pointer on the route scale, the power trace, the ridden part of the map and the current week on the load scope. On the body it is the go key (ride this, start ride, resume, done) with `ink-on-yellow` text. Also the text selection colour. It is identical in both finishes.

### Secondary
- **On Green** (`lamp-on` on the body, `glass-on-target` on the glass): on, connected, selected, on target, ahead of plan. Lamps, the active selector lamp, the checked switch track, the "on target" word under the meter.
- **Stop Red** (`stop-red` and `lamp-alarm` on the body, `glass-over` on the glass): stop, alarm, destructive, over target. Text of finish / delete / remove keys, the alarm notice lamp, the "over" word under the meter, the alarm cue.
- **Under Blue** (`glass-under`): under target or behind plan. Glass only.
- **Busy Amber** (`lamp-busy`): a lamp that is connecting, waiting or holding an unfinished ride; it blinks at 1.2s when live.

### Tertiary
- **Road ramp** (`road-descent`, `road-flat`, `road-rise`, `road-climb`, `road-steep`, `road-severe`, `road-wall`): gradient bands at below -2%, under 2%, 4%, 6%, 8%, 10% and above. Flat road is neutral grey and descents steel; climbs run one warm sequence from sand through ochre and orange to vermilion and rose, so colour appears only where the road has something to say. Draws the road line and tints the land beneath it on the route profile and the next 2 km strip, the scenic road edge, gradient percentages drawn on those charts, and the square chip beside a gradient figure or a climb row.

### Neutral
- **Body** (`body` / `body-anthracite`): the page behind everything.
- **Face** (`face`): raised panel tone for the top fascia, the ride fascia, notices, dialogs, hovered and selected rows.
- **Face Recess** (`face-recess`): pressed and hovered keys, the active selector position, disabled keys, inline code.
- **Well** (`well`): the recessed tone of every text field and select. Darker than the body in both finishes.
- **Key** and **Key Edge** (`key`, `key-edge`): the key cap and its 1px border; `key-edge` also borders fields, selector banks and dialogs.
- **Hairline** (`hairline`): dividers between rows and panels. Section rules and table header rules use `ink` instead.
- **Ink** and **Legend** (`ink`, `legend`): text and its quiet companion for legends, units, metadata and placeholders.
- **Glass** (`glass`, `glass-anthracite`, `glass-hairline`, `glass-ink`, `glass-legend`): the window, its 1px cell dividers, its numerals and its legends. Only the glass background shifts between finishes.

### Named Rules
**The Colour Is Code Rule.** A hue appears only where it carries its meaning: yellow is the rider, green is on or on target, red is stop, alarm or over, blue is under or behind. If a coloured element would mean nothing with its hue removed, it should be ink or legend grey.

**The Road Ramp Rule.** The seven-step gradient ramp colours the road and its direct annotations, and nothing else. It never colours a key, a lamp, a numeral cell or a state.

**The Never Colour Alone Rule.** Every coloured state also carries a word or a position: the meter word reads "on target", the needle sits left or right of centre, a lamp has a label beside it.

## Typography

**Display Font:** Helvetica Neue (with Helvetica, Nimbus Sans, Liberation Sans, Arial, sans-serif)
**Body Font:** the same stack
**Label/Mono Font:** the same stack; `ui-monospace` appears only for inline code

**Character:** One platform grotesque does everything. By owner decision no font is fetched or embedded, so Arial on Windows and Roboto-class faces on Android are the accepted voice there. Figures are tabular everywhere.

### Hierarchy
- **Display** (500, `min(54cqh, 30cqw)`, line-height 0.84, -0.04em): the power numeral. Sized from its glass cell, uncapped. Drops to `23cqw` when the value is wide.
- **Display secondary** (500, `min(58cqh, 27cqw)`, 0.9, -0.03em): cadence, speed, heart rate, gradient; the target value uses `min(20cqh, 11cqw)`.
- **Headline** (500, 2.25rem, 1.1, -0.015em; 1.75rem at 760px and below): route name, view titles, finish line.
- **Title** (500, 1.375rem, 1.2): section headings. **Subtitle** (500, 1.0625rem, 1.3) for minor groups.
- **Figure** (500, 1.625rem, 1.1): static readouts on glass summaries; the lead figure of a summary is 3rem; the riding stats row is 1.25rem.
- **Cue** (500, 1.125rem, 1.25): the single current instruction on the glass.
- **Body** (400, 1rem, 1.5): prose, capped at 68ch. Secondary text is 0.875rem or 0.8125rem in `legend`.
- **Key** (500, 0.9375rem, +0.01em): key and selector labels.
- **Label** (400, 0.75rem, 1.2, +0.03em, lowercase): legends over glass cells, table headers, control group legends. Units trail their numeral at about 0.45em, weight 400, never below 11px.

### Named Rules
**The One Weight Rule.** Numerals are 500, always. Importance is carried by size, never by a heavier weight. Body copy is 400; 700 is reserved for the wordmark and small engraved marks.

**The Lowercase Legend Rule.** Legends, key labels, navigation and units are lowercase ("ride this", "to go", "trainer difficulty"). Headings and sentences use sentence case. Acronyms and unit symbols keep their capitals (FTP, ERG, NP, W, kJ).

**The Container Numeral Rule.** Live numerals size in container units (`cqh` / `cqw`) from the cell that holds them, with a minimum of both axes so they never clip.

## Layout

A sticky top fascia holds the wordmark, a four-position selector bank for the sections (home, ride, rides, settings), and the device keys. Views sit in a column up to 1440px wide with a fluid side pad of `max(2vw, 16px)`. Spacing is a seven-step scale from 4px to 48px; 12px and 16px do most of the work, 32px separates panels, 48px separates sections.

Home, the first section, stacks three bands: the riding log glass across the full width; 32px beneath it the library bar, with the "Routes" heading and its count at the left and the type selector bank and a search field up to 300px wide at the right, wrapping when short of room; then the route overview across the full width, one ruled grid per group, with the add-routes panel beneath. A route opens in its own view under the home tab: a small bar with "all routes" at the left and "previous" and "next" at the right, then the route detail with the yellow key. Settings is an auto-fit grid of sections at least 400px wide, each opened by a 1px ink rule. Forms auto-fill at 170px minimum.

The glass is laid out as a grid whose gap is 1px over the glass hairline tone, so cells are divided by engraved lines rather than boxed. Riding layout: power cell (1.3fr) beside a 2x2 of secondary readings (1fr), then the cue across the full width, then the scopes (route scale 2.2fr beside next 2 km 1fr, trace beside map), then an eight-cell stats row.

The riding log uses the same grid: the cue line across the top, then three cells in a 1.25fr / 1fr / 1.15fr row (figures, load scope, last rides), each opened by a legend on one shared baseline. At 1100px and below the figures run full width as a six-column strip with the scope and the rides side by side beneath; at 760px and below the three cells stack and the figures return to three columns.

While riding, the ride view owns the viewport. At 900px wide and 600px tall or more the page locks to `100dvh` with no scroll, the top fascia and notices are hidden, rows flex to fill, and legends and the cue scale with viewport height. Below 720px tall the trace and map row is dropped. Below 900px wide the same fit applies in one column of scopes, the stats row shows only its three key cells, and the fascia docks full width to the bottom with safe-area padding. At 760px and below everything is one column, the section selector becomes a four-across row, the library bar's type bank and search field each take the full width, and tables reflow to two-column rows.

Touch targets are 44px at minimum, 48px by default, 52 to 64px on the ride fascia and 72px on the phone remote.

## Elevation & Depth

Flat. There is no shadow anywhere in the system. Depth is tonal and comes in three steps on the body: the recessed `well` for things you type into, the `body` itself, and the lighter `face` and `key` tones for things you press or read. The glass is the single deep surface. Edges are 1px lines. The only overlay treatment is a flat scrim behind a dialog.

### Named Rules
**The Flat Fascia Rule.** Nothing casts a shadow or glows. A key is distinguished by its 1px edge and lighter cap, and answers a press by moving down 1px and taking the recess tone.

**The One Glass Rule.** Live and recorded signals (numerals, meter, cue, charts, map, summaries, the riding log) sit on the glass. The cue line may carry one small neutral key that answers it: reconnect on a trainer alarm, resume for an unfinished ride, show route for a suggestion. No other controls sit on the glass, and the yellow key stays on the body.

## Shapes

Rectangular with barely eased corners. Keys, fields, selector banks, notices and the toast take 2px. The two container surfaces, the glass and the fascia, and dialogs take 6px. Meter parts and ramp chips take 1px. Circles are reserved for lamps (8px, 6px inside selector positions) and the switch. Chart keys are 10px by 2px dashes. Borders are always 1px; a dashed 1px edge marks the drop target and turns solid on hover.

**The Lamp And Chip Rule.** Round means state: a lamp is off, on, busy or alarm. Square means road: a chip is a gradient band. Neither is used as ornament.

## Components

### Buttons
Flat push keys: quiet until pressed, with one yellow key per screen.
- **Shape:** rectangular with 2px corners, 1px `key-edge` border, 48px minimum height, 16px side padding, weight 500 lowercase label.
- **Default key:** `key` cap, `ink` label. Hover takes `face-recess`. Press moves 1px down (80ms) with the background settling in 120ms.
- **Go key:** `rider-yellow` with `rider-yellow-edge` border and `ink-on-yellow` label; lighter on hover, deeper on press. One per screen, on the action that puts the rider on the road or completes the flow.
- **Ghost key:** transparent with a `hairline` border for secondary actions; hover takes `face` and a `key-edge` border.
- **Stop key:** any key with `stop-red` label text for finish, delete and remove. The cap stays neutral.
- **Sizes:** small 44px for rows and tables; ride fascia keys 56px with the main key 64px tall and at least 220px wide; phone remote main key 72px. While riding, the main key is a neutral "pause"; yellow returns for start and resume.
- **Disabled:** `face-recess` cap, `hairline` border, `legend` label.
- **Focus:** 2px solid outline in `ink`, offset 2px (inset on selector positions and list rows); `glass-ink` on the glass.

### Selector bank
A row of joined positions in one 2px-cornered frame, used for section navigation, view, trainer mode, the route type filter in the library bar and the per-route type bank under the route name in the route detail. Each position carries a 6px lamp before its lowercase label; the active position takes `face-recess`, `ink` text and a green lamp. Positions are 44px tall, 52px on the ride fascia, divided by 1px `key-edge` lines.
- **Counts:** a filter position may carry its count after the label (0.8125rem, 400, `legend`, 6px gap).
- **Disabled:** a position with nothing behind it keeps its place with no fill and its label and count in `lamp-off`.
- **Phones:** at 760px and below a type bank spans the full width and its positions share the row at 0.875rem with 8px side padding; the lamps stay and the counts are hidden.
- **Type bank in the route detail:** sits beside a 0.8125rem `legend` "type" legend, 12px under the route name; pressing a position sets the route's type.

### Device keys and lamps
Small keys (44px, 0.875rem) in the top fascia, each led by an 8px lamp: grey off, green connected, amber blinking while connecting. The same lamp-and-label pair, without a key, reports trainer, heart rate and demo rider on the ride fascia and row status in lists.

### Switch
A 34px by 18px track with a 12px round thumb. Off: `face-recess` track, `legend` thumb. On: green track, white thumb moved 16px (150ms).

### Stepper
A joined minus key, value and plus key in one frame (56px keys, 52px tall, value at 1.125rem weight 500) for trainer difficulty and intensity. It replaces any slider.

### Inputs / Fields
- **Style:** `well` background, 1px `key-edge` border, 2px corners, 48px tall, 12px side padding, 1rem text. Placeholders are lowercase in `legend`.
- **Labels:** above the field at 0.8125rem in `legend`, 6px gap.
- **Focus:** the system 2px ink outline; no glow or border colour shift.
- **Search:** the same field with the native search appearance reset. Its cancel control is redrawn as a 16px cross of two diagonal strokes in `legend`. Up to 300px wide in the library bar, full width at 760px and below.

### Cards / Containers
- **Glass:** `glass` background, 6px corners, no border, cells divided by 1px `glass-hairline` lines, cell padding 12px by 16px (12px by 24px for the power cell and cue).
- **Fascia:** `face` background, 1px `hairline` border, 6px corners, 12px by 16px padding; sticky to the bottom of the ride view.
- **Notice:** `face` strip with 1px border and 2px corners, led by an amber lamp (red for an alarm), with its action key at the right.
- **Section:** not a card. A 1px `ink` rule above a title, content beneath, no surrounding box.
- **Dialog:** `face`, 1px `key-edge` border, 6px corners, 24px padding, up to 600px wide, over a flat dark scrim; actions right-aligned.
- **Toast:** inverted (`ink` background, `body` text), 2px corners, centred above the fascia, fades in 200ms.

### Lists and tables
The route overview shows every route's profile without opening it. Routes are grouped under a 1.0625rem heading with a count: road, gravel and mtb first, then training by purpose (recovery, endurance, tempo, sweet spot, threshold, VO2max, anaerobic, race days, tests), shortest first within a group. Each group is a ruled grid on the body under a 1px ink rule, cells divided by hairlines (228px minimum columns, two columns on phones). A cell is one pressable tile: the name at weight 500 on up to two lines (inside a purpose group it drops what the heading already says), a 64px glass scope (48px on phones) with the profile drawn as a ramp-coloured road over tinted land, and a last line that leads with plan time in ink at weight 500 and ends with distance and climbing in `legend`; a training session shows its hardest plan target ("104% FTP") in place of climbing. All scopes share a 400 m minimum height scale, so a flat ride draws flat. The suggested route carries an engraved NEXT mark and a route with a best time a PB mark. Hover takes `face`; there is no selected state, because pressing a tile opens the route. Tables right-align figures, left-align the first column, and put 0.75rem lowercase headers over a 1px ink rule; rows divide with hairlines.

### Navigation
The section selector bank (home, ride, rides, settings) in the top fascia beside the 1.5rem weight 700 wordmark. The first position, home, holds the riding log and the route library. At 760px and below it becomes a full-width four-across row. While riding, the top fascia is hidden entirely.

### Centre-tune meter (signature)
A horizontal track on the glass, divided into twelfths by hairlines, with a lighter centre band for the on-target window and a 3px `glass-ink` centre line. The yellow needle travels left for under and right for over (180ms ease-out). Beneath it, the low and high limits sit at the ends in legend type, and the centre word gives the watt delta and state ("-7 W · on target") in blue, green or red. With no target the needle dims to 30%.

### Route scale and scopes (signature)
The route profile is drawn as a tuning scale: the road is a 2 to 4px line in the road-ramp colour over a glass-coloured land mass tinted 62% with the same colour, the ridden part dimmed, a yellow "you" pointer with a round head, a grey "plan" or "best" ghost pointer, and legend-grey axis figures on hairline grid lines. Captions sit top-left of each scope in label type with 10px by 2px keys for each trace. Power is yellow, target is `glass-ink`, heart rate is a dashed `glass-legend` line; red never draws a trace. Canvas labels are weight 500 and lowercase where they are legends.

### Riding log (signature)
Home's one glass window: what to ride next and the evidence for it.
- **Cue line:** across the top, at least 76px tall with 16px block padding and a hairline beneath: a label-type legend that says what the line is ("suggested next ride", "unfinished ride" or "getting started"), the route name as the headline, a sentence giving the advice and its reason, and the cue key (see Cue line). With no rides logged and no unfinished ride the riding log is not shown at all; home then starts with the route filters.
- **Cells:** three, divided by 1px `glass-hairline` lines, each under a label-type legend on one baseline ("last 7 days", "load · last 6 weeks", "last rides") with a hairline under it. The cells stay hidden until a ride is logged.
- **Figures:** load, 4-week average, time, rides and distance for the last 7 days in a three-column grid. Load is the lead figure at 3rem across two cells; the rest are figure size. At 760px and below the lead is 2.25rem and the rest 1.375rem.
- **Load scope:** six weekly bars, oldest first, each with its value above and its week date below. Past weeks are `glass-legend` at 55%; the current week is `rider-yellow` with its value in `glass-ink` and the label "now". The 4-week average is a 1px dashed `glass-legend` line across the bars, named in the caption by a dashed 10px by 2px key. At least 196px tall, 120px at 760px and below.
- **Last rides:** the three most recent rides as two-line rows of at least 56px (52px at 760px and below), divided by hairlines: the name at 0.9375rem weight 500 with an ellipsis, then the date at the left and time, power and load at the right in 0.8125rem `glass-legend`. Each row is pressable and opens its ride detail; hover takes a slightly lighter glass tone and focus draws the `glass-ink` outline inset by 2px.
- **Responsive:** three cells above 1100px; figures full width with scope and rides side by side from 1100px down to 761px; stacked at 760px and below.

### Library bar and route filters
The "Routes" heading with its count ("9 of 63" when filtered), a quiet "clear filters" text key that appears only while a filter is on, and a search field up to 300px wide. Beneath it one fascia holds the filters as selector banks, each led by a label-type legend: type (all, road, gravel, mtb, training, with counts and disabled zero positions), minutes of plan time (any, < 45, 45–75, 75–120, 120 +), and, only when type is training, purpose (all, then the nine training groups) on its own row. Bands use the rounded minutes the tiles show. On phones each bank takes a full row under its legend, counts are hidden, and purpose becomes a native select.

### Cue line
One instruction at a time across the full glass width, led by a lamp: green live, yellow blinking when paused, red on a dark red ground for an alarm. One small key (44px, neutral) may sit at the right to answer the cue: reconnect on an alarm, resume for an unfinished ride, show route for a suggestion.

On home the cue tops the riding log and adds a second line of evidence under the instruction (0.875rem, 400, `glass-legend`). Its lamp is green for a suggestion, yellow and blinking (the paused state) for an unfinished ride, and off when there is nothing to suggest. At 760px and below the evidence drops to 0.8125rem, the route facts are left out and the key wraps beneath the text.

## Do's and Don'ts

### Do:
- **Do** put every live or recorded signal on the glass and every control on the body; the one small key that answers the cue is the only control on the glass.
- **Do** keep the glass identical in both finishes; only the body changes between off-white and anthracite.
- **Do** set numerals at weight 500 and make them bigger, not bolder, when they matter more.
- **Do** write legends, key labels and units in lowercase, and headings in sentence case.
- **Do** size live numerals in container units so the same view works from a phone to a TV.
- **Do** give one screen one yellow key, on the action that moves the rider forward.
- **Do** pair every coloured state with a word or a position.
- **Do** divide with 1px lines and tonal steps: `well` for fields, `face` for panels, `key` for caps.
- **Do** keep motion to state changes of 80 to 200ms, and remove it under reduced motion.

### Don't:
- **Don't** use shadow, glow or blur for elevation. Depth is tone and a 1px edge.
- **Don't** use yellow, green, red or blue for decoration, emphasis or branding.
- **Don't** use the road ramp for anything that is not the road.
- **Don't** fetch or embed a webfont; the platform grotesque is the owner's decision.
- **Don't** lay out readings as equal-weight boxed cards; the glass is one window with a clear lead numeral.
- **Don't** use a round dot as ornament or a square chip as a state lamp.
- **Don't** put a slider on the ride fascia; adjustments are stepped keys.
- **Don't** show app chrome while riding; the ride view owns the viewport.
