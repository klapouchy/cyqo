# cyqo

An indoor training app for smart trainers (built for Garmin Tacx) that runs entirely in the browser.

**Open it:** https://klapouchy.github.io/cyqo/ (Chrome or Edge on Windows, macOS, ChromeOS or Android; on iPhone/iPad use the Bluefy browser).

## What it does

- **First open:** asks your weight and whether you know your FTP. If you don't, it estimates one from how much you ride and suggests the 20-minute FTP test as your first ride. The test result replaces the estimate. Settings can change both numbers at any time.
- **Your data, said plainly:** the Rides tab and every ride summary say where rides are saved (this browser, your data folder, Strava), and warn when a ride exists only in the browser. Rides you posted to Strava can be loaded back with *get my rides back*.

- In **English and Polish**. The app picks the language from your browser; change it in **Settings → App → language**.

- Rides GPX routes on your trainer over Bluetooth (FTMS, with Tacx FE-C fallback): **Sim** mode sends the road's gradient, **ERG** mode holds target watts.
- Builds a pacing plan from your FTP: targets for every climb, a flat target, and a ghost to race.
- Live dashboard plus an optional **Scenic** view of the road ahead.
- **Phone remote**: press *Phone*, scan the QR code, control the ride from the handlebars.
- Pause, auto-pause, save for later and resume; every ride saves itself as you go.
- **Rides** lists every ride. Delete one from its row, or press *select rides* to tick several and delete them together.
- Post rides to Strava as Virtual Rides, or download `.tcx`. Import routes from Strava, Komoot, Ride with GPS or any `.gpx`.
- New built-in routes are added to an existing library automatically, once per library version.
- Optional **data folder** (Chrome or Edge on a computer): rides, imported routes and settings are also written to a folder on your disk as plain files, so they survive a browser crash and can move between computers. See [Your data](#your-data).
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

Everything (routes, rides, settings, Strava keys) stays in your browser's storage. Nothing is sent to a server.

Browser storage is tied to one browser on one computer, and clearing site data removes it. **Settings → Your data** gives two ways to keep a copy outside the browser:

### Data folder (Chrome or Edge on a computer)

Choose a folder on your disk and cyqo keeps it up to date by itself: every ride with its full recording, the routes you imported, and your settings. Rides are written a second or two after they change (once a minute while riding).

```
cyqo-data/
  README.md        what the folder is
  rides.md         your ride log as a Markdown table, newest first
  rides/<id>.json  one file per ride, with its recording
  routes/<id>.json one file per imported route
  settings.json    FTP, weight, bike and drag figures, mode, difficulty, intensity, theme
  deleted.json     ids of rides and routes you removed
```

- **After a browser crash or cleared site data:** open cyqo, choose the same folder, and everything in it is read back.
- **A second computer:** put the folder somewhere that syncs (iCloud Drive, Dropbox, a USB stick) and choose it there too. Each ride, each route and the settings are merged separately and the newest copy wins; a browser with untouched default settings takes the folder's. Changes made on another computer are picked up when cyqo is opened or reloaded, not while it is running.
- The browser may ask for permission to the folder again in a new session; a notice on Home says so, with a `reconnect` key. Until then, new rides are only kept in the browser.
- Built-in routes are not written (every copy of cyqo has them), and Strava keys are never written.
- `rides.md` is a readable copy; the `.json` files are what cyqo reads back.

Safari, Firefox and phone browsers have no folder access; use the backup file there.

### Rides back from Strava

When Strava is connected, **get my rides back** (Settings → Strava, or the empty Rides tab) loads every ride that cyqo posted and that is missing here: its numbers and its second-by-second recording. It matches each ride to its route by the name it was posted under. It loads up to 40 rides at a time because Strava limits requests; press again 15 minutes later for more. Rides never posted to Strava, imported routes and settings are not on Strava: the data folder or the backup file covers those.

### Backup file

`download backup` saves everything in one file and `restore from backup` reads it in another browser.

## Languages

English and Polish. On first open the app takes the first English or Polish entry in the browser's language list, and falls back to English. The choice in Settings is stored with the other settings.

In `index.html` every piece of text carries both languages side by side:

- Text in the markup is English, with Polish in a `data-pl` attribute (`data-pl-t` for the first text node of an element that has children, `data-pl-<attribute>` for attributes such as `aria-label`).
- Text built in JavaScript is written as `tl('English', 'Polski')`. `plur(n, …)` picks the plural form.
- Built-in routes and workouts keep their English name as their identity. Their Polish name (`pn`) and both descriptions (`d`, `pd`) are looked up by that name, so a library made in one language shows correctly in the other.

Polish copy is informal, avoids gendered verb forms, and keeps the decimal point as a dot.

## Licence and credits

MIT licence (see [LICENSE](LICENSE)).

Includes [PeerJS](https://peerjs.com) (MIT) for the phone remote and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase (MIT).
