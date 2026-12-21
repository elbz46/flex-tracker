# £65 Flex Tracker

A web version of the £65 Flex Tracker spreadsheet: weekly forecast vs actual sales and labour hours, with the hours each day can flex (sales variance ÷ £65) and who was manager on duty.

**Live site:** https://elbz46.github.io/flex-tracker/

## How it works

- **GM** enters forecast sales and forecast hours for the week.
- **MOD** enters actual sales and actual hours at the end of each day, and picks MOD AM / MOD PM.
- **Variance** = actual − forecast, shown once an actual is entered.
- **Target variance** = sales variance ÷ flex rate (£65 by default): the hours the rota was allowed to move.
- A day is **Within flex** (green, ✓) when the hours variance is below the target, and **Over flex** (red, ▲) when it is above.

Each week is saved separately. Use the arrows at the top to move between weeks, and Settings to change the flex rate or the list of managers.

## Data

Figures are stored in the browser you enter them in (`localStorage`); they are not shared between devices. Use **Export** to download a week as CSV.

## Hosting

A single self-contained `index.html` with no external files, served by GitHub Pages from the `main` branch.
