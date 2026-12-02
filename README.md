# Fitness & Sport Tracker

A phone-first training log for people who run, lift and race karts. It pulls your activities from Strava, and you log the rest: morning checks, kart sessions, gym workouts, food, bodyweight, swims and niggles. A built-in coach answers questions about your own data and cites published research.

It's a single HTML file built to run as a **Claude artifact**. It uses Claude's artifact features for storage, the Strava connector, file downloads and the AI coach, so it won't work if you open the file straight in a browser.

## What it does

- **Dashboard:** goals with progress and an on-track verdict, a morning readiness check (green, amber or red), coach tips, and your last 4 weeks against the 4 before.
- **Activities:** every Strava activity, with heart rate, laps and speed.
- **Sport:**
  - Karting: sessions by championship and kart type, a picker of UK outdoor circuits, track layouts drawn from a GPS activity or a map photo, and best laps by layout and kart type.
  - Gym: imports the MacroFactor Workouts export, counts working sets per week, and estimates 1-rep max on key lifts.
- **Health:** nutrition totals, fasting, bodyweight, swims, and injuries and niggles.
- **Trends:** weekly miles, easy-run heart rate, kart pace, and an evidence locker of the studies behind the tips.
- **Ask coach:** chat that reads your logged data. It runs on the viewer's own Claude usage.
- **Export:** everything as an .xlsx spreadsheet or a .json backup.

## Use it yourself

### Before you start

- **A Claude account** at [claude.ai](https://claude.ai).
- **A paid Strava subscription.** Claude's Strava connector needs one.
- **The coach uses your own Claude usage.** Each question counts towards your plan's limits.
- **Gym import reads MacroFactor Workouts exports only.** You can still use the rest of the app without it.
- **Built for the UK.** Distances are in miles, and the track list covers UK outdoor circuits. You can add your own tracks.

### Set up (about 10 minutes)

1. **Download the app.** Open [`index.html`](index.html) on this page and click the download icon.
2. **Connect Strava to Claude.** Go to claude.ai Settings → Connectors and add Strava.
3. **Publish your own copy.** Start a new chat on claude.ai, attach `index.html`, and send this prompt:

   > Publish the attached index.html as an artifact exactly as it is, without changing the code.

4. **Open the app and allow Strava.** Open the artifact Claude makes. When it asks to read Strava, choose **Allow**.
5. **Load your history.** Go to **Data & settings** and tap **Load full history**. Big histories load in batches, so tap **Continue loading history** if it stops part way.
6. **Fill in your settings.** Set your weekly miles target and easy-run heart rate ceiling. Then fill in "About you" so the coach knows your sports and background.

Your copy is private to you. Your data lives in your own artifact's storage. It isn't in this repo, and nobody else who uses the app can see it.

### Get updates

When this repo changes, download the new `index.html`. Then ask Claude, in the chat where you made your copy, to replace the artifact's code with the new file. Your logged data stays as it is.

## Settings

| Setting | Used for | Default |
| --- | --- | --- |
| Weekly miles target | Weekly chart and the miles goal | 25 |
| Easy-run heart rate ceiling | Easy-run tips, goal and chart | 145 bpm |
| Usual resting HR | Morning readiness check | Median of your last 28 days of checks |
| Name on kart timing sheets | Matching you in imported results | None |
| About you | Context for the coach | Treated as a keen amateur |

## Limits

- Football and karting performance is self-reported.
- A season gives a small sample. Treat any link between fitness and race pace as a trend, not proof.
- 1-rep max figures are estimates (Epley formula, adjusted for reps in reserve).
- The UK track list was compiled in November 2026. Check a circuit's own site before you travel.
- The coach gives general training information. It isn't medical advice.

## Contributing

Issues and pull requests are welcome. The whole app lives in `index.html`: styles at the top, then state, Strava sync, derived metrics, charts, coach tips and the views.

## Licence

MIT. See [LICENSE](LICENSE).
