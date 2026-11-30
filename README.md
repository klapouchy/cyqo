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
- 8 built-in training workouts (FTP test, threshold, VO2max, over-unders, endurance, mountain day, punchy, recovery). The GPX files are in [`workouts/`](workouts/).

## Your data

Everything (routes, rides, settings, Strava keys) stays in your browser's storage. Nothing is sent to a server. Use **Settings → Your data** to back up or move to another browser.

## Licence and credits

MIT licence (see [LICENSE](LICENSE)).

Includes [PeerJS](https://peerjs.com) (MIT) for the phone remote and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase (MIT).
