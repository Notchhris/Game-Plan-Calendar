# 🏁 Game Plan Calendar

A personal sports calendar for NBA, NFL, MLB, soccer, tennis, UFC and motorsport: see what's on any day, where to watch it in the US, and keep a record of every race you've watched and how good it was.

It started as a tool for one race fan and is built to grow, with more series and more sports to come. If other people find it useful, even better.

## What it does

- **Welcome setup:** the first time you open it, it asks your name, then which sports you want: **NBA**, **NFL**, **MLB**, **Football**, **Tennis**, **UFC** and **Racing**. Each sport gets its own step: pick your NBA, NFL and MLB teams, pick soccer leagues and then (optionally) your teams, and pick your racing series. Tennis and UFC need no picks because every event is added. Your name personalizes the greeting, the countdown and your ratings.
- **NBA:** your teams' games with tip-off times in Eastern time and the national TV channel (ABC, ESPN, NBC/Peacock, Prime Video), otherwise League Pass or local TV. The 2026–27 schedule is currently loaded through December 31.
- **NFL:** the rest of the 2026 regular season with kickoff times and channels (from [nflverse/nfldata](https://github.com/nflverse/nfldata)), plus the playoff rounds and Super Bowl LXI.
- **MLB:** each team's 2027 opening game and league-wide dates (Spring Training, Opening Night, Home Run Derby, All-Star Game). Full team schedules are still to come.
- **Football (soccer):** Premier League, La Liga, Serie A, Bundesliga and Ligue 1 fixtures (from [openfootball/football.json](https://github.com/openfootball/football.json)) and the Champions League and Europa League (from uefa.com), all in Eastern time. A league with no teams picked shows every match.
- **Tennis:** the 2027 Grand Slams, ATP Masters 1000, WTA 1000 and both season Finals.
- **UFC:** every upcoming numbered event and Fight Night with early prelims, prelims and main card times when announced, streaming on Paramount+.
- **Profile:** the person icon in the top right lets you change your name, see your quick stats, or redo the welcome setup.
- **My events:** everything you follow on one page: upcoming UFC cards and tennis events, your teams' next games, your soccer leagues' next matches, and each racing series with 2027 facts, last season's champion and final standings, and your saved links.
- **Discover:** sports and racing series you don't follow yet. NBA, NFL, MLB and soccer open a picker; tennis, UFC and racing series add with one click. Only what you follow shows in the filters and on the calendar, so adding more sports later keeps the main page clean.
- **2027 season, ten series:** Formula 1, NASCAR Cup, MotoGP, IndyCar, WEC, Formula E, WRC, IMSA, WorldSBK and Supercars, taken from each series' official calendar (185 races).
- **Month calendar:** race weekends show as colored bars across every day they run. The race day is solid and practice days are lighter.
- **Day view:** click a day to see every event that's on and each session (practice, qualifying, sprint, race) with its start time. When official times aren't out yet, they show "TBA", and you can type one in yourself.
- **Filters:** show or hide any of your teams, soccer leagues, tennis, UFC or racing series with one click.
- **Where to watch:** the US broadcaster or streaming service for each race, with a rough monthly subscription price.
- **Watched & rated tab:** tick a race as watched and rate it from 1 to 10. You'll see your overall average, an average for each series, and your best and lowest rated races.
- **Countdown:** a live countdown to the next session.
- **Links:** save your own links for NBA, UFC and each racing series (live timing, streams, forums). They show on every event in that series. Add one straight from any event with **Add a link for every … event**, and tick **Make it my "Watch on" link** to use it as the watch link on all of that series' events. Click **Edit** on an event to change the watch link for the whole series or delete any saved link.
- **Safe editing:** add, edit or delete events. Deleted races can be restored later from their day.
- **Backup:** copy your data out, or paste it back in to restore.

## How to use it

It's a single HTML file with no build step and no install.

- **Online:** turn on GitHub Pages for this repository (Settings → Pages → Branch: `main`). The app will be at `https://notchhris.github.io/game-plan-calendar/`.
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

## Standings

Last season's final standings live in the `STAND` list in `index.html`. Once the 2027 seasons start, the Wednesday update also refreshes them with the current standings.

The Wednesday update also keeps NFL, soccer and tennis current through the `UPD` list in `index.html`: it fills in kickoff times as they're announced (including NFL Week 18 and flexed games), moves rescheduled matches, and adds NFL playoff games and Champions League / Europa League knockout ties once they're set. Each `UPD` entry is keyed by event id and re-applied whenever it changes, so it also updates calendars that are already saved in a browser.

## Good to know

- Session lists follow each series' usual weekend format until official schedules come out, so the exact order may change.
- Subscription prices are US monthly prices checked in December 2026. Streaming prices change often, so check the service before you sign up.
- Some 2027 calendars (MotoGP, WorldSBK) are still marked provisional by their series.
- The series photos are press photos with team and sponsor branding, and are used here for a personal project. Replace them with your own or freely licensed images before using the app commercially.

## Project layout

```
index.html   the whole app: page, styles, season data and code
img/         one wide photo per racing series, used on the welcome and Discover cards (NBA, UFC and sport images coming)
img/sq/      square crops of the same photos, used on the My events cards
img/nba/     NBA team logos (one per team code, white square tiles)
img/nfl/     NFL team logos (one per team code, white square tiles)
img/sport/   sport logos for the setup and Discover cards (nba, nfl, mlb, soccer = Football, tennis, ufc)
img/sport/sq/ square sport logos for the My events cards (ufc, tennis)
README.md    this file
```

## Working on it together

1. Make a branch for your change.
2. Open `index.html` in a browser to test it, since there's nothing to build.
3. Open a pull request with a short note on what changed.

The season data (`SEASON`, `FMT`, `OFFICIAL`, `PRICES`, `STAND`, `NBA_GAMES`, `UFC_EVENTS`) sits together near the top of the script, so schedule updates and feature work rarely get in each other's way.

## Ideas for later

- Pull Formula 1 times straight from a public data feed (OpenF1 or Jolpica) once the app is hosted on GitHub Pages.
- Calendar export, so races show up in your phone's calendar.
- Notes on each race, and syncing your data across devices.
