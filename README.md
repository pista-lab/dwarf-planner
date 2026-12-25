# Simple Sky Planner

See the best deep-sky targets for the next 5 nights at a glance—filtered by your own scanned horizon. Free, zero install, and privacy-first: no camera footage or horizon profiles are ever uploaded to a server.

**Live web app:** https://pista-lab.github.io/simple-sky-planner/

## Why Simple Sky Planner
* **Your horizon first:** Scan obstacles with your phone's camera and stabilized compass (`horizon_mapper.html`), tune 8 cardinal directions, or import `horizon.txt`.
* **5-night glanceable forecast:** Nighttime cloud cover (Open-Meteo), moon phase, rise/set times, and a single full-night panorama chart.
* **Expandable Top 10:** Tap any target for a colored altitude bell curve (horizon + cloud cover), peak time, max altitude, moon separation, and framing/exposure guidance.
* **Zero install, works on any setup:** Runs in mobile Chrome via HTTPS. Defaults to wide-field framing (e.g., Dwarf Mini `2.13° × 1.2°`) and adapts easily to other smart scopes or field rigs.

## Privacy & Local Storage
* **Camera & horizon stay on your device:** Video frames are processed live in the browser and never recorded or transmitted.
* **Browser persistence only:** Your horizon profile is stored locally in `localStorage` so the mapper and planner stay linked without accounts or backend databases.
* **Weather requests:** Coordinates are sent only to Open-Meteo to fetch hourly sky forecasts.

## Screenshots
| 5-Night Overview | Expandable Target Curve | Horizon Mapper |
| :---: | :---: | :---: |
| ![5-Night Overview](screenshots/planner.png) | ![Target Detail](screenshots/target.png) | ![Horizon Mapper](screenshots/mapper.png) |

## Quick Start
1. Open the app in your mobile browser and set **Location** (GPS or city search).
2. Set **Horizon** (8-point sliders, `horizon.txt`, or **Horizon Mapper**).
3. Tap a target in the Top 10 to inspect its usable window and altitude curve.

## Support
If it saves you time under clear skies, you can leave a small voluntary tip on [PayPal.me](https://paypal.me/YOUR_HANDLE).
