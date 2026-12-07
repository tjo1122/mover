# PLAN-FORMAT.md — the contract for `plan.json`

You own this file. The app is a dumb runner: it renders whatever is in `plan.json`,
caches the last good copy for offline use (basement gym, zero signal), and shows a
banner when it's offline. Change anything here; the app follows.

## Schema

```jsonc
{
  "version": 1,                 // bump when you change the shape
  "week": "2026-12-13",         // ISO date of the week's Sunday — display only, app never gates on it
  "label": "Week 2 · Whatever", // shown under the MOVER title
  "author": "Jill",
  "days": [                     // MUST be exactly 7 entries, in this order
    { "day": "Sun", "workout": { ... } },   // or "workout": null for a rest day
    { "day": "Mon", "workout": null },
    { "day": "Tue", "workout": { ... } },
    { "day": "Wed", "workout": { ... } },
    { "day": "Thu", "workout": { ... } },
    { "day": "Fri", "workout": { ... } },
    { "day": "Sat", "workout": { ... } }
  ]
}
```

### workout

```jsonc
{
  "name": "Daily Ankles",
  "focus": "Ankles, Lower Body",        // short tag, shown in the card
  "description": "One or two sentences.", // shown on the day card
  "exercises": [ ... ]                  // 1..N, in the order you want them performed
}
```

### exercise

```jsonc
{
  "name": "Tibialis Raises",
  "variant": "Wall",                    // optional: "Bodyweight", "Seated", "Band"…
  "youtubeId": "lMFKmxKbOxE",           // the 11-char ID from youtube.com/watch?v=…
  "sets": 2,                            // 1..5 (app assumes sane values)
  "reps": "10–15",                      // free text: "5 each direction", "~45s"…
  "workSeconds": 45,                    // timer length for the work phase (10..300)
  "restSeconds": 45,                    // timer length for the rest phase (0 = none)
  "cues": ["Back against the wall", "Lift toes as high as you can"]  // max 3, ≤ 60 chars each
}
```

All fields are optional except `name` and `youtubeId` (a missing video just renders
a blank panel — the timer still works). Defaults if omitted: sets 1, work 45, rest 45.

## Flow the app runs (don't fight it)

1. Day card → **LET'S MOVE**
2. One movement per screen: demo video (muted auto-play, tap for sound) → cues → **GET READY**
3. Work countdown → beep → rest countdown → beep → next set / next movement
4. Rest ends **auto-advance**; swipe left or **SKIP →** jumps ahead at any point
5. Finish screen logs the day, week tiles show a ✓

## Publishing (after editing)

```sh
cd ~/workout
git add plan.json
git commit -m "week N: <one line>"
git push
```

The Mac is logged into GitHub as tjo1122, so a plain `git push` just works.
GitHub Pages redeploys in about a minute; the phone picks it up next open.
**Keep the file valid JSON** — a syntax error means the app falls back to the last
good cached plan (and tells Tj it's offline/stale).
