---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Surface brief: cyqo app (index.html)

Scope: the whole single-file app (Routes, Ride, Rides, ride detail / finish, Settings, dialogs, phone remote). Visitor mode: Operate.

Audience and job: a rider mid-effort reading the screen from a phone on the bars up to a TV across the room; the same rider off the bike choosing a route and reviewing rides. Task: hold the target power on the road under the wheels, with one instruction at a time.

Constraints: single HTML file, no build, no network requests for assets; storage keys unchanged; owner-pinned direction "as if Dieter Rams designed it"; approved behaviour changes are listed in PRODUCT.md.

## Direction contract

THESIS: cyqo is a receiver tuned to a road. The rider is the pointer on the scale; holding target power is holding the needle on centre. Refuses the category default of equal-weight dashboard cards and the gamified neon cockpit.

OWN-WORLD: Braun hi-fi panel (regie / audio 310). Lacquered body in two finishes (off-white, anthracite); every live signal sits behind one black glass window; hairline engraved dividers; lowercase grotesque legends; flat rectangular push keys with 2px corners; round lamps. Colour is code only: yellow is the rider (pointer, needle, the go key), green is on, red is stop or alarm, blue is under. The gradient ramp colours the road and nothing else. System grotesque, tabular figures.

STORY: the rider sees their watts, sees the needle against target, reads one cue, pedals. Off the bike they pick a route, read its scale, press the yellow key.

FIRST VIEWPORT: Ride, riding, no scroll, no header. One glass window fills the screen: power numeral at left taking about a third of the height with the centre-tune meter and target beneath it; cadence, speed, heart rate, gradient in a 2x2 beside it; the cue line across the full width; the route as a tuning scale with the yellow pointer, next 2 km beside it; trace and map; a quiet stats row. Below the glass a fascia with one wide pause key. Numerals size from their container, uncapped.

SIGNATURE INTERACTION: the centre-tune meter. Needle travels left for under, right for over, with the word and watt delta beside it; the route scale pointer slides as distance accrues; keys depress. Motion is state only, 120 to 200 ms.

FORM: hi-fi receiver panel, candidate 3 of 7 on the ordered Rams list (ET66 calculator, AB clock dials, hi-fi panel, T1000 scale, SK4, Vitsoe 606, Braun print identity). Seed key 314556ee, degraded roll, no challengers.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance

## Resolved with the owner

- Type (2026-11-30). Asked: "The redesign sets all type in the platform grotesque: Helvetica Neue on Mac/iPhone, but Arial on Windows and Roboto on Android (the main Bluetooth platforms) ... Which do you want?" Owner's answer: "Platform grotesque (Recommended)". Arial and Roboto are therefore the accepted display voice on Windows and Android; no font is fetched or embedded.

## Unresolved

- Header theme key removed; theme stays in Settings.
