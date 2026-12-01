# cyqo

An indoor training app for smart trainers (built for Garmin Tacx) that runs entirely in the browser.

**Open it:** https://klapouchy.github.io/cyqo/ (Chrome or Edge on Windows, macOS, ChromeOS or Android; on iPhone/iPad use the Bluefy browser).

## What it does

- Rides GPX routes on your trainer over Bluetooth (FTMS, with Tacx FE-C fallback): **Sim** mode sends the road's gradient, **ERG** mode holds target watts.
- Builds a pacing plan from your FTP: targets for every climb, a flat target, and a ghost to race.
- Live dashboard plus an optional **Scenic** view of the road ahead.
- **Phone remote**: press *Phone*, scan the QR code, control the ride from the handlebars.
- Pause, auto-pause, save for later and resume; every ride saves itself as you go.
- Post rides to Strava as Virtual Rides, or download `.tcx`. Import routes from Strava, Komoot, Ride with GPS or any `.gpx`.
- New built-in routes are added to an existing library automatically, once per library version.
- **Home** shows the last 7 days, six weeks of training load, your last rides and a suggestion for the next one. The suggestion comes from fixed rules over your ride history, computed in the browser; no AI model is involved.
- Home shows every route with its elevation profile on one page, grouped by type and purpose, so you can compare them without opening each one. Search routes and filter them by type (road, gravel, mtb, training), by plan time and, for training, by purpose. Type is guessed on import and can be changed per route.
- 52 built-in training workouts, grouped by purpose: recovery, endurance, tempo, sweet spot, threshold, VO2max, anaerobic, race days and tests. Each is a terrain profile built so the pacing plan turns it into the session in its name ("4 × 8 min climbs" plans as four 8-minute climbs at about 104% FTP for a 75 kg rider at 250 W). The first eight are also GPX files in [`workouts/`](workouts/).
- 11 built-in real routes, all under 150 km, as GPX in [`routes/`](routes/):
  - **Road:** Mont Ventoux from Bédoin (21 km), Passo dello Stelvio from Prato (24 km), Sella Ronda (50 km), Tour of Flanders blue loop (80 km), Serra de Tramuntana from Andratx to Pollença (110 km).
  - **Gravel:** Strade Bianche (136 km), Strade Bianche gravel sectors (60 km), Salzburg – Genneralm gravel tour (91 km).
  - **MTB:** Karwendel loop (63 km), Seiser Alm hut tour (22 km), Tremalzo big tour (32 km).

## Built-in routes: sources and licence

The tracks in [`routes/`](routes/) (also embedded in `index.html`) are derived from OpenStreetMap, © OpenStreetMap contributors, and are available under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/). They are not covered by this repository's MIT licence.

- Flanders, Strade Bianche, Salzburg – Genneralm, Karwendel, Seiser Alm and Tremalzo follow signed routes as mapped in OpenStreetMap route relations (ids are in each route's description), read through [Waymarked Trails](https://waymarkedtrails.org). "Strade Bianche gravel sectors" is km 19 to 79 of the full signed route.
- Ventoux, Stelvio, Sella Ronda and Tramuntana were routed on OpenStreetMap roads between named places and passes with [BRouter](https://brouter.de).
- Elevation is from SRTM (the four routed road routes) and EU-DEM, produced using Copernicus data and information funded by the European Union (the six signed routes), sampled through [Open Topo Data](https://www.opentopodata.org) and smoothed. Tunnels and bridges are interpolated. Expect terrain-model error on steep off-road sections: gradients there are approximate.
- Unpaved distances come from OpenStreetMap surface tags.

## Your data

Everything (routes, rides, settings, Strava keys) stays in your browser's storage. Nothing is sent to a server. Use **Settings → Your data** to back up or move to another browser.

## Licence and credits

MIT licence (see [LICENSE](LICENSE)).

Includes [PeerJS](https://peerjs.com) (MIT) for the phone remote and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase (MIT).
