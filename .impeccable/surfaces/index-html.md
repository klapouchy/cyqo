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

## Home (2026-12-01)

Extension inside the established world; no new identity. The first tab is renamed from "routes" to "home" and gains two things above and around the existing route list and detail.

Owner's request: "redesing the home page - so routes can be searched and filetered by type - road, gravel,mtb or trainings - also homepage should have summary of last rides and inisghts/suggestion what next based on activity - is there hosted llm mini that can do that offline on a static page?"

Resolved with the owner:

- Insights. Asked how the "what next" suggestion should be produced (rules, rules plus Chrome's built-in model, rules plus a WebLLM download). Owner's answer: "Rules only (Recommended)". No model is loaded or fetched.
- Navigation. Asked where the home lives. Owner's answer: "Home replaces Routes (Recommended)". Tabs are home, ride, rides, settings.

Structure:

- Riding log: one glass window. The cue line across the top carries one instruction for the next ride and the evidence for it, with a neutral "show route" key (the yellow key stays on "ride this"). Beneath it, three cells divided by hairlines, each under a legend on one baseline: five figures for the last 7 days with load as the lead figure beside its 4-week average, a six-week load scope with the current week in rider yellow and the average as a dashed line, and the last three rides, each opening its ride detail. When a saved unfinished ride exists the cue shows that instead of a suggestion, with the paused lamp and a "resume" key.
- Library bar: "Routes" with the count, a selector bank for type (all, road, gravel, mtb, training) with counts, and a search field matching name, description and source.
- Route detail: a type bank under the route name sets the route's type.

Behaviour:

- Route type is stored on the route as `kind`. Built-in workouts are training. Imports are guessed from the GPX track type, the Strava route sub-type or activity sport type, and name keywords, defaulting to road; the owner can change it per route.
- Load is hours × (normalized power ÷ FTP)² × 100 at the current FTP setting. Demo rides and rides under a minute are excluded from the log and the suggestion.
- Suggestion rules, first match wins: no rides; 10 or more days off; load 50% over the 4-week average; hard ride today or yesterday; three days in a row; no hard session in 7 days; two hard sessions and nothing over 90 minutes in 14 days; load 25% under average; otherwise the next steady route. Routes are classed easy, steady, long or hard from their pacing plan and the least recently ridden match is offered.

System change approved by the owner (2026-12-01). Asked: "Keep the key beside the suggestion and widen the rule, or move the key off the glass?" Owner's answer: "Keep key, widen rule (Recommended)". The One Glass Rule now allows one small key in the cue line to answer it (reconnect, resume, show route); no other controls sit on the glass. Last-ride rows on the glass open their ride detail.

Home, second pass (2026-12-01). Owner's feedback on the first build: "I see 8 routes - there should be at least 50 training rotues - also the homepage is confusing - Start with recovery - why it's there? redesign it".

- The cue line now names itself with a legend, leads with the route name, and gives the advice and its reason in one sentence. With no rides logged it explains the panel and offers an easy first ride instead of issuing an unexplained instruction.
- Built-in routes are topped up automatically once per library version, so an existing library is no longer left with empty types and a key at the bottom of the page.
- 44 workouts added (52 in all). The list is grouped by type and, within training, by purpose; rows lead with plan time; the suggested route is marked NEXT.
- Built-in sessions are classed for the suggestion by their group (a recovery ride is "easy" whatever its plan intensity).

Home, third pass (2026-12-01). Owner's request: "redesign it would be good to see overview all off rides with charts not having me click through". Asked which list was meant, the owner chose "Route library".

- The name-only list and side-by-side detail are replaced by a route overview: every route as a tile with its elevation profile in a small glass scope, grouped by type and purpose in ruled grids on the body.
- A route opens in its own view under the home tab, with previous and next keys (and the left and right arrow keys) to step through the current filter, and "all routes" (or Escape) to return to the same scroll position.
- The yellow key stays on "ride this" in the route view; tiles are neutral.

Home, fourth pass (2026-12-01). Owner's request: "redesign index.html routes and filters remove this getting started" (quoting the empty-state panel text).

- The getting-started panel is removed. The riding log appears only when there is a suggestion or an unfinished ride.
- Filters move into one fascia of selector banks: type, minutes of plan time, and purpose when type is training. A "clear filters" key appears while any filter is on.
- Route tiles lead their last line with plan time; training tiles show the hardest plan target instead of climbing.

Settings, data folder (2026-12-01). Owner's question: "would it be possible to store the progres in md files or some sort of database locally - so it's easy to move it between computers or when a browser crashes so no data is lost".

- "Your data" in Settings now has two headed parts: "Data folder" (one sentence on what it does, a lamp with the folder's state, and the keys "choose data folder", "reconnect", "change folder", "stop using it") and "Backup file" (the existing download and restore keys). Browsers without folder access see one sentence pointing at the backup file instead.
- Lamp states: off (no folder), green (folder name and last save time), amber (permission needed again), red (folder can't be reached, with the browser's reason).
- When the folder needs permission again, a notice on Home says new rides are only kept in the browser, with a "reconnect" key. It uses the existing notice component.
- No new components or tokens.

Rides, select mode (2026-12-01). Owner's request: "add ability o delete rides"; asked what was missing beside the existing per-row delete, the owner chose "Delete several at once (Recommended)".

- A "select rides" key sits at the right of the Rides heading when there are two or more rides.
- In select mode each row leads with a checkbox and the whole row toggles it (shift-click takes a range). Row actions and the link on the route name are hidden, so the mode has one job. The ride on the bike cannot be selected.
- A fascia docked to the bottom of the view carries the count, "select all" or "select none", "select N demo rides" when there are demo rides, the red-text delete key that states its count, and "done". Escape or leaving the tab ends the mode.
- One confirm for the lot. It states the riding time and distance being removed, and says so when a selected ride is a best time, is unfinished, or will also be removed from the data folder.
- No new tokens. The bar reuses the fascia and the sticky dock of the ride controls; the checkbox is native with ink accent.

Languages (2026-12-02). Owner's request: "add translations into english and polish - simplify the language - automatically guess language".

- Every string exists in English and Polish; the language is guessed from the browser and can be set in Settings, App, language (the page reloads).
- English copy was simplified: short sentences, one idea each, plain verbs ("Can't connect", "Rides save by themselves"). Headings changed with it: "Rider" is "You and your bike", "Your pacing guide" is "Your power targets", "How the trainer is controlled" is "How cyqo controls the trainer".
- Polish is informal, with no gendered verb forms. Terms are fixed: jazda, trasa, podjazd, moc, cel, tętno, kadencja, nachylenie, trenażer, rekord, duch, obciążenie.
- Layout changes made for Polish: on phones the section selector uses 14px type and tighter padding so "ustawienia" fits; the ride stat "climbed" is "w górę"; the heart-rate axis reads "200/min".

First-run setup and data clarity (2026-12-02). Owner's words are quoted in PRODUCT.md.

- Setup is a fascia at the top of Home, shown only to a browser with no saved settings: heading, one sentence, weight field, a yes/no bank for "do you know your FTP?", then either an FTP field or a four-position bank for riding volume, a status sentence with the estimate, the yellow save key and a "skip for now" link. The riding log stays hidden until setup is done.
- With an estimated FTP the cue line reads "suggested first ride" and names the FTP test, with the reason and the two ways out (ride something else, type the FTP).
- Saved status uses existing parts: the notice (green lamp when every ride has a second copy, amber with a "keep a second copy" key when one does not), a lamp line under the notes of a ride summary, and a ruled four-row list with lamps in Settings.
- New keys: "get my rides back" in the Strava section and in the empty Rides state.

Ride views (2026-12-02). Owner's words are quoted in PRODUCT.md.

- Scenic is a drone view on the same black glass: the camera sits 6.5 m behind and 3 m above the rider, the road is drawn in perspective from the route's bends and gradients, and its edge lines carry the gradient colour ramp. Speed reads from the centre dashes, marker posts every 20 m and trees. Signs keep their old meaning: km posts, climb boards in the gradient colour, a dotted banner at each top, a chequered one at the finish. The ghost rides ahead or behind as a grey rider.
- Game elements stay small and on the glass: a green pill counting time on target (with the best streak), and for 8 seconds after a top, the climb time against the plan.
- Media is the third position of the view bank. The readout becomes a quarter-width column (power and target, the four secondary figures, the cue, three key stats); the rest is a face panel with a bank for watch, listen and favourites, ruled rows for sources and items, and a black stage for video. (A read position with a large-type reader was built first and removed at the owner's request.) On phones the readout is a strip across the top.
- The panel states on every screen where the content comes from and under which licence.

Media: radio, favourites, fresher lists (2026-12-02). Owner's words are quoted in PRODUCT.md.

- The kind bank has a fourth position, favourites. A row is now a row with two keys: the main key opens the item, a square ☆ key at the right edge keeps it. ★ in ink means kept, ☆ in the muted tone means not. Un-starring in the favourites list leaves the row in place until the list is drawn again, so a slip can be undone.
- The first topic of every source is the one that changes by itself; fixed subjects follow it.
- A live station shows "live" after its name and has no resume position.
- World radio is the only source that can carry adverts. Its line, its list footer and the note under the sources all say so.
- Radio globe is the Radiocast site in a frame that fills the panel under the bar. It is the one place where another product's look appears inside cyqo; the bar above it and the source line below it stay cyqo's own and name the site.
- On phones the kind bank is hidden once a source is open, to leave room for the list.

Shadow rider (2026-12-02). Owner's words are quoted in PRODUCT.md.

- The shadow is the same rider figure in the muted tone at 70%. Far up the road it shrinks to a dot, so it carries a name tag of one size ("your best · 42 m") on a hairline stem, drawn above everything else in the scene.
- Bottom right of the scenic picture: distance in large figures, under it "your shadow is ahead" or "behind" and the shadow's time. Green when the shadow is behind.
- Settings → Preferences has the switch, under auto-pause. Copy says "shadow rider" and "ghost" together, because the rest of the app already says ghost.

Settings (2026-12-02). Owner: "make the settings page easier to use - keep the dieter rams look".

What was wrong: seven blocks in two columns of equal row height, so the eye zig-zagged and short blocks left holes; the power targets sat at the bottom, far from the FTP field that produces them; nothing said that changes save by themselves; two drop-down lists hid three choices each.

- One column of sections in task order: you and your bike, preferences, your data, Strava, phone remote, how it works. Each opens with the ink rule and its heading, as before.
- A section index stands to the left on wide screens and stays in view: text keys with a lamp, like the tab bank. The lamp follows the section being read; a press scrolls to it and moves focus to its heading. On phones the index is a wrapped row of keys above the first section.
- FTP and weight come first. The power targets table stands beside them (below on phones), so a change to FTP is seen at once. Bike weight, CdA and Crr sit under their own small heading with a line that says they can be left alone.
- Preferences is a ruled list: name and one line of explanation on the left, the control on the right. Switches for auto-pause and shadow rider; banks of three keys for language and theme.
- Help is last and is not mixed with settings. The riding keys are a ruled list with drawn key caps.
- Under the page title: "Changes save by themselves, straight away."
- Running text in settings is held to 68 characters; ruled lists to 720 px.

Media keys on the phone remote (2026-12-02). Under the ride keys, below an ink rule: the source as a legend, the title, a row of three keys (previous, play or pause, next), the volume stepper in the same form as the difficulty stepper, then the favourites as full-width keys with the source under the name. The play key is a plain key: yellow stays with the ride start key alone.

Media line-up (2026-12-02). ARTE, ARTE Concert and Vimeo items open in the provider's own player, in a frame that fills the panel between cyqo's bar (back key, title, star) and cyqo's source line. The source line names the provider and says "shown in its own player". Settings rows use the class `pref`; `opt` belongs to the optional ride controls and must not be reused.
