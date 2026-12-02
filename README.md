# VALORANT ASCEND

A drill-based Valorant improvement course for climbing from Silver to Diamond. It runs in the browser, installs as a PWA, and keeps your progress on your own device.

**Live:** https://abedinm.github.io/valorant-ascend/

## What is in it

The top bar has nine views: Dashboard, Modules, Daily, Agents, Mechanics, Combat, Pathway, Intel and Schedule.

- **Modules and Daily** - checklist-based training modules and a daily log (focus, games played, goal hit) with a weekly habit tracker.
- **Agents, Mechanics, Combat** - agent fit, aim and movement drills, and combat trainers.
- **Pathway** - a 3D rank roadmap drawn with Three.js.
- **Intel** - pulls your account, MMR and recent competitive matches from the [HenrikDev](https://docs.henrikdev.xyz/) community API by Riot ID and works out improvement metrics. Results are cached, so the view still works offline afterwards.

## Run it

Static only, no install:

```powershell
python -m http.server 8150
```

With the optional backend (Python standard library only, no `pip install`):

```powershell
python server.py
```

Then open http://localhost:8150.

| Environment variable | Effect |
|---|---|
| `PORT` | Port to listen on (default `8150`) |
| `APP_PASSPHRASE` | Turns on a passphrase login gate when set |
| `HDEV_API_KEY` | Enables the server-side HenrikDev proxy, so the key never reaches the browser |
| `DATA_DIR` | Where server data lives (default `./data`) |

The backend adds signed session cookies, SQLite progress sync at `/api/state`, login rate limiting (5 attempts per 15 minutes per IP) and security headers (CSP, nosniff, frame denial). Without it, the app saves progress in `localStorage` only.

## Stack

Vanilla JavaScript, HTML and CSS, Three.js (r128, from a CDN), a service worker for offline use, and Python's `http.server` with SQLite for the optional backend.

## Licence

All rights reserved. The code is public for viewing and evaluation only; see [LICENSE](LICENSE).
