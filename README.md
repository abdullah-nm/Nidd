# نِدّ | NIDD

Interactive prototype for **AI Financial Analysis** (IS 498 graduation project, King Saud University, team 6872).
NIDD compares a Saudi TASI-listed company with peers from the same sector, picked by a stated rule, and shows
performance and relative pricing side by side with the source of every figure. It never says a stock is cheap or
expensive and never recommends buying or selling.

## Run
Open `index.html` in a browser, or:
```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
No build step and no dependencies. Arabic and English, light and dark mode.

## Fonts
The UI uses the Thmanyah typeface when it is installed on your device, and falls back to IBM Plex Sans Arabic.
The Thmanyah font files are **not** in this repo: their licence forbids hosting or redistributing them.
To use them locally, put the woff2 files in a `fonts/` folder next to `index.html` (it is git-ignored).

## Demo data
All companies and figures are fictional. See `CLAUDE.md` for the demo cases and the rules the prototype follows.
