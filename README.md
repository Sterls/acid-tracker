# Acid Tracker

A tiny, offline-first logger for reflux / throat / heartbeat episodes.

- **One tap** on *Log episode* records the time. A sheet then opens with optional point-and-click details (throat shot, heartbeat in throat, burp after, pulse, situation, strength, note). Every tap auto-saves; just close it if you don't want to add anything.
- **Quick buttons** log context events: meal, snack, coffee, Gaviscon, omeprazole. Episodes automatically show how long after food / coffee they happened.
- **Patterns** tab: episodes per day, time of day, how many came within 2 h of food or coffee, most common details.
- **Export** CSV/JSON (e.g. to show a GP) and import JSON.

Data lives only in your browser's `localStorage` on that device. No accounts, no server, no dependencies.

## Run it

It's static, so any host works. Easiest: **Settings → Pages → Deploy from branch → `main` / root**, then open
`https://sterls.github.io/acid-tracker/` on your phone and use *Add to Home Screen*.

Locally: `python3 -m http.server` in this folder and open http://localhost:8000.
