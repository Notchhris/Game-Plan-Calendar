# 🏁 Race Calendar

A personal motorsport calendar: see what's racing on any day, where to watch it in the US, and keep a record of every race you've watched and how good it was.

It started as a tool for one race fan. If other people find it useful, even better.

## What it does

- **Welcome setup:** the first time you open it, it asks your name and which series you follow, then shows a calendar with only those series. Your name personalizes the greeting, the countdown and your ratings. Change it any time with **My series**.
- **2027 season, ten series:** Formula 1, NASCAR Cup, MotoGP, IndyCar, WEC, Formula E, WRC, IMSA, WorldSBK and Supercars, taken from each series' official calendar (185 races).
- **Month calendar:** race weekends show as colored bars across every day they run. The race day is solid and practice days are lighter.
- **Day view:** click a day to see every event that's on and each session (practice, qualifying, sprint, race) with its start time. When official times aren't out yet, they show "TBA", and you can type one in yourself.
- **Filters:** show or hide any series with one click.
- **Where to watch:** the US broadcaster or streaming service for each race, with a rough monthly subscription price.
- **Watched & rated tab:** tick a race as watched and rate it from 1 to 10. You'll see your overall average, an average for each series, and your best and lowest rated races.
- **Countdown:** a live countdown to the next session.
- **Series links:** save your own links for each series (live timing, streams, forums). They show on every race in that series.
- **Safe editing:** add, edit or delete races. Deleted races can be restored later from their day.
- **Backup:** copy your data out, or paste it back in to restore.

## How to use it

It's a single HTML file with no build step and no install.

- **Online:** turn on GitHub Pages for this repository (Settings → Pages → Branch: `main`). The app will be at `https://notchhris.github.io/race-calendar/`.
- **On your computer:** download `index.html` and open it in any browser.

Your watched races, ratings, typed-in times and links are saved in your browser's local storage. They stay on that device and browser only, so use **Back up or restore your calendar** at the bottom of the page to move them somewhere else.

## Keeping times up to date

Most series publish exact session times only a few weeks before each event. Every **Wednesday** (a quiet day between race weekends), the official series sites are checked for newly published times. Any new ones are converted to US Eastern time and added to the `OFFICIAL` list near the top of the script in `index.html`.

When official times arrive for a race, they replace that race's placeholder session list, including any times you typed in for it. Your ratings, watched races and links are never touched.

To add times by hand, add an entry to `OFFICIAL`:

```js
'2027-01-16|Mexico City E-Prix':[
  ['Practice 1','2027-01-15','17:15'],
  ['E-Prix','2027-01-16','16:05']
]
```

The key is `race day|race title`, and each session is `[name, date, start time in ET]`.

## Good to know

- Session lists follow each series' usual weekend format until official schedules come out, so the exact order may change.
- Subscription prices are US monthly prices checked in December 2026. Streaming prices change often, so check the service before you sign up.
- Some 2027 calendars (MotoGP, WorldSBK) are still marked provisional by their series.

## Project layout

```
index.html   the whole app: page, styles, season data and code
README.md    this file
```

## Working on it together

1. Make a branch for your change.
2. Open `index.html` in a browser to test it, since there's nothing to build.
3. Open a pull request with a short note on what changed.

The season data (`SEASON`, `FMT`, `OFFICIAL`, `PRICES`) sits together near the top of the script, so schedule updates and feature work rarely get in each other's way.

## Ideas for later

- Pull Formula 1 times straight from a public data feed (OpenF1 or Jolpica) once the app is hosted on GitHub Pages.
- Calendar export, so races show up in your phone's calendar.
- Notes on each race, and syncing your data across devices.
