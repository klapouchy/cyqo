# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Indoor cyclists with a smart trainer (built for Garmin Tacx; any FTMS trainer, with Tacx FE-C fallback) riding in Chrome or Edge, or Bluefy on iPhone/iPad.

Two situations:

- **On the bike, mid-effort.** Hands sweaty, attention narrow, heart rate high. The screen is whatever the rider owns: a phone or tablet on the bars, a laptop or monitor about a metre away, or a TV across the room (confirmed 2026-11-30: all of these; the ride screen must scale from phone to TV). A phone can also act as a handlebar remote for a bigger screen.
- **Off the bike, planning.** Choosing or importing a route, reading how to pace its climbs, reviewing past rides, setting FTP and weights.

The app is public (GitHub Pages, MIT licence); riders arrive with no account and no onboarding call.

## Product Purpose

Ride real GPX routes indoors with a pacing plan built from the rider's FTP: a power target for every climb, a flat target, and a ghost to race (the plan, or the rider's own best). Success is a rider who holds the right power on each climb, finishes, and has the ride saved and ready to post.

## Positioning

Runs entirely in the browser as one HTML file. No account, no server, no subscription: routes, rides, settings and Strava keys stay in the browser's storage, and the rider can also have rides, imported routes and settings written to a folder on their own disk. The pacing plan and ghost are computed from the rider's own FTP on the actual road profile, and the trainer is driven directly over Web Bluetooth.

## Operating Context

- Trainer control: **Sim** mode sends the road gradient (scaled by trainer difficulty); **ERG** mode holds the plan's target watts (scaled by intensity).
- Routes: drop `.gpx` files, paste a Strava / Komoot / Ride with GPS / `.gpx` link, pick from the rider's Strava, or use the 8 built-in training workouts.
- Riding: live power (3 s), cadence, speed, heart rate, gradient; route profile, next 2 km, 10-minute power trace, map; an optional Scenic side-on road view.
- Rides save themselves every 20 seconds; pause, auto-pause, save for later and resume. Finished rides post to Strava as Virtual Rides or download as `.tcx`.
- Phone remote pairs by QR code (PeerJS, or BroadcastChannel in the same browser).
- Keyboard while riding: Space start/pause, F full screen, V switch view, arrow up/down adjust difficulty or intensity.

## Capabilities and Constraints

- Single `index.html`, no build step, deployed as a static file. Vendored PeerJS and qrcode-generator stay inline.
- Storage names are a compatibility contract and must not change: localStorage keys `fv.*`, IndexedDB database `faux-ventoux` (stores `routes`, `rides`, `tracks`), remote channel names `dot-remote-*` / `dotrc-*`, the `window.FV` test hook.
- Web Bluetooth only exists in Chromium browsers; everything except trainer control must work without it (Demo rider).
- Behaviour changes approved for the 2026-11 redesign: ride-mode controls (chrome hidden while riding, one Pause, the rest when paused or on demand, steppers instead of the slider); a trainer gate at Start (connect or ride in demo) and a persistent on-dashboard trainer-loss alarm; a full finish screen that reopens from Rides as a ride detail, with Strava primary only when connected; demo rides flagged and excluded from personal bests, ghosts and Strava.
- Behaviour changes approved on 2026-12-01: the first tab is "home" in place of "routes"; it carries a riding log (last 7 days, six weeks of load, last three rides) and one next-ride suggestion. Asked how the suggestion should be produced, the owner chose "Rules only (Recommended)": fixed rules over ride history, no AI model loaded or fetched. Routes carry a type (road, gravel, mtb, training), guessed on import and editable, and can be filtered by type and searched. Demo rides are excluded from the log and the suggestion.
- Data folder (2026-12-01). The owner asked whether progress could be stored "in md files or some sort of database locally - so it's easy to move it between computers or when a browser crashes so no data is lost". Built as an optional folder chosen in Settings (File System Access API, Chrome and Edge on a computer): one JSON file per ride and per imported route, `settings.json`, `deleted.json`, and a generated `rides.md` log. Browser storage stays the working copy; the folder is read when the app opens and written after each change, newest copy of each record wins. Built-in routes and Strava keys are never written. It adds storage without renaming any: a second IndexedDB database `cyqo-folder` (store `kv`, the folder handle), localStorage keys `fv.settingsAt`, `fv.settingsSig`, `fv.folderSeen`, `fv.folderTomb`, and an optional `upd` timestamp on routes. The file names and JSON shapes in the folder (`app: 'cyqo'`, `v: 1`) are now part of the compatibility contract.
- Deleting several rides (2026-12-01). The owner asked to "add ability o delete rides"; told that one-at-a-time delete already existed, they chose "Delete several at once (Recommended)". Rides has a select mode: tick rides, then one delete with one confirm.
- Languages (2026-12-02). Owner's request: "add translations into english and polish - simplify the language - automatically guess language". The app is in English and Polish, chosen from the browser's language list with English as the fallback, and changeable in Settings (`lang` in settings: `auto`, `en`, `pl`). English copy was rewritten in shorter, plainer sentences in the same pass; the jokes in the old copy ("The carpet survived", "The mountain will wait") were removed as part of that. Built-in route names stay the stored identity; Polish names and descriptions are display-only.
- First-run setup (2026-12-02). Owner: "if there is a new user who does not know his/hers ftp there should be evaulation first". Asked which kind, the owner chose "Estimate now, test later (Recommended)" and "Skip age (Recommended)". A new browser shows a setup panel on Home: weight, and FTP if known; otherwise an estimate from riding volume (1.8, 2.3, 2.8 or 3.3 W/kg), flagged in settings as `ftpEst`. While the flag is set, Home suggests the 20-minute FTP test, and finishing that test as a real ride sets FTP to 95% of the best 20 minutes and clears the flag. Typing an FTP in Settings also clears it. Demo rides never change FTP. New settings keys: `setup`, `ftpEst`.
- Data clarity (2026-12-02). Owner: "I want it make clear to the user that the data is saved or can be pulled from strava - something that does not require users to think". The app now states where data is: a line on Rides (amber with one key when a ride exists only in the browser), a line on every ride summary, and a four-row list in Settings (this browser, data folder, Strava, backup file). Rides posted from cyqo can be loaded back from Strava (matched by the upload id `fauxventoux-<ride id>`). New localStorage key: `fv.backupAt`.
- Ride views (2026-12-02). Owner: "I want the animation to be more professional or gamefy it a little bit - right now there is no visual queue how fast a bike is moving - also add a split view when rigding - 1/4 can be telemetry and the other part of the screen is educational part where users can watch videos, listen to podcasts, read something (come up with ideas - make sure these services are free, no commercials - valuable, high quality)", then "I would like the animation to look like a drone is following the rider". Scenic is now a chase camera behind and above the rider, with an on-target streak and climb results. A third view, media, shows telemetry in a quarter of the screen and a panel for watching, listening and reading. This is an approved exception to "no network requests": the media sources (listed in README) are contacted only when the rider picks one. New settings value: `view: split`. New localStorage keys: `fv.media`, `fv.mkind`, `fv.readSize`, `fv.readScroll`.
- Media: radio, favourites, fresher lists (2026-12-02). Owner: "for music add radio - https://radio.garden/ or similar - movies,books should be auto updated - if I star something - it should be save to my favorites - find better selections". Radio Garden itself cannot be embedded (its page refuses framing, its API has no cross-origin access), so radio is three sources: 19 hand-checked stations without adverts, SomaFM, and the Radio Browser directory. The directory is the one place where adverts can appear; the owner asked for world radio, and the screen says so. Every list opens on a topic that changes by itself (this week, this year, now). Khan Academy's 2010 archive was dropped; classic films and Wikisource were added. Favourites are a settings value, `favs`, synced with the data folder and the backup.
- Shadow rider switch (2026-12-02). Owner: "if I completed a route and ride it again show a shadow rider with my previous time - make this optional but on by default". The ghost of the fastest finished ride already existed but was a few grey pixels at normal gaps and never showed its time. It now carries a name tag with its distance and a corner readout with gap and time. New settings value `ghost` (default on, synced). Off means no shadow and no plan marker; the time comparison falls back to the plan. "Previous" is read as fastest, not most recent; the owner has not confirmed that reading.
- Radio globe (2026-12-02). Owner: "remove radio garden if it canno the opened within the window - is there a similar app". The Radio Garden link is gone. Radiocast (a globe over the Radio Browser directory) loads in a frame and is embedded as a listen source. It is the only part of the media view that cyqo does not draw: a third-party page with its own visit counter (Simple Analytics) and station adverts. Also tested: Radio-Map (loads, looks up the visitor's location by network address) and World Radio Map (loads, carries Google adverts); both left out.
- Audiobooks removed (2026-12-02). Owner: "remove wolne lektury. libri vox". Listening is now radio only.
- Reading removed (2026-12-02). Owner: "remove reading tab". The media view has three positions: watch, listen, favourites. Wikipedia, Wikisource, the large-type reader and its `fv.readSize` and `fv.readScroll` keys are gone.
- Settings page (2026-12-02). Owner: "make the settings page easier to use - keep the dieter rams look". Same settings, same storage; regrouped in the order riders need them, with a section index. Language and theme are banks of keys instead of drop-down lists. No setting was added or removed.
- Media keys on the phone remote (2026-12-02). Owner: "add the controls from phone as well for media". The remote shows what is open on the big screen with play/pause, previous/next and volume, and lists up to eight favourites to start from the bars. The radio globe is another site in a frame, so the remote says it has its own controls. New remote commands: `mplay`, `mskip`, `mvol`, `mfav`; the status message carries a `media` object. The line under the media sources about free content and adverts was removed at the owner's request; each source still says on its own line when it can carry adverts.
- Media line-up (2026-12-02). Owner asked to "suggest what can be added to watch - this has to be interesting - documentaries etc" and "suggest a better media for watch and listen - show it to me first"; shown a proposal with a recommended pick, they answered "that works". Added: ARTE documentaries and ARTE Concert (catalogue from ARTE's public page API in the app language, played in ARTE's embed player), Vimeo Staff Picks (Vimeo's player), a documentaries shelf in classic films, NASA documentaries, NTS Infinite Mixtapes, BBC World Service. Removed: MIT OpenCourseWare, the world radio list. Third-party players run in a sandboxed frame without permission to navigate the top page. Not chosen: BBC podcasts (adverts outside the UK), the Internet Archive live-concert archive.
- Undecided: imperial units, dashboard customisation, sorting in Rides, other bulk actions in Rides.

## Brand Commitments

- Name: **cyqo**.
- Visual direction pinned by the owner on 2026-11-30, verbatim: "redesing it as if dieter rams designed it".
- Asked which current identity elements are binding (black dot mark, gradient colour ramp, copy voice, Scenic view), the owner ticked no option and typed the Rams instruction instead. None was named as binding, so none is recorded as a brand commitment. *Interpretation (not the owner's words):* the gradient-to-colour encoding, the copy voice and the Scenic view are kept as product content and function, and may be restyled.

## Evidence on Hand

- 52 built-in workouts: eight with authored descriptions (`workouts/*.gpx`, embedded as points) and 44 stored as terrain recipes, each generated and checked against the app's own pacing plan for a 75 kg rider at 250 W FTP. Requested by the owner on 2026-12-01 ("there should be at least 50 training rotues").
- Eleven built-in real routes under 150 km for the road, gravel and mtb types (`routes/*.gpx`, embedded in `index.html`), requested by the owner on 2026-12-01 ("source routes for all of the categories - keep them under 150km"). Tracks are derived from OpenStreetMap (ODbL); sources and method are in `README.md`.
- `README.md` feature list.
- No testimonials, user counts, benchmarks or press. Do not invent any.

## Product Principles

1. The ride screen is the product. Everything else exists to get a rider onto it and to keep what they did.
2. One instruction at a time: the plan is spoken as a single current cue, not left for the rider to derive.
3. Nothing is lost. Rides save themselves, pauses are free, and a dropped connection is survivable.
4. The rider's data stays with the rider.
5. No trainer, no problem: every surface is explorable with the Demo rider, and demo data never pollutes real records.

## Accessibility & Inclusion

Legibility at distance and under effort is a product requirement, not a nicety: primary numerals must scale with the viewport from phone to TV, and state must never be carried by colour alone.
