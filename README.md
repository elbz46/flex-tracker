# £65 Flex Tracker

A web version of the £65 Flex Tracker spreadsheet: weekly forecast vs actual sales and labour hours, with the hours each day can flex (sales variance ÷ £65).

**Live site:** https://elbz46.github.io/flex-tracker/

## How it works

- **GM** enters forecast sales and forecast hours for the week.
- Actual sales and actual hours are entered at the end of each day.
- **Variance** = actual − forecast, shown once an actual is entered.
- **Target variance** = sales variance ÷ flex rate (£65 by default): the hours the rota was allowed to move.
- A day is **Within flex** (green, ✓) when the hours variance is below the target, and **Over flex** (red, ▲) when it is above.

Each week is saved separately. Use the arrows at the top to move between weeks, and Settings to change the flex rate. Print fits one A4 page (landscape).

## Install as an app

It is a Progressive Web App, so it can be installed and works offline.

- **iPhone / iPad (Safari):** Share → Add to Home Screen.
- **Android (Chrome):** menu ⋮ → Install app.
- **Desktop (Chrome / Edge):** the install icon at the right of the address bar.

## Data

Figures are stored in the browser you enter them in (`localStorage`); they are not shared between devices. Use **Export** to download a week as CSV.

## Hosting

A self-contained `index.html` plus `manifest.webmanifest`, `sw.js` (offline cache) and icons, served by GitHub Pages from the `main` branch. When changing files the service worker caches, bump `VERSION` in `sw.js`.
