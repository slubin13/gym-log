# Gym Log

A single-file workout logger for the phone. Paste a week's program in as plain
text, then tap an RPE for every set while you're at the machine.

Live at **https://slubin13.github.io/gym-log/** — open it in Safari on iPhone
and use Share → *Add to Home Screen* to get a standalone app icon.

## How it works

**Import.** Paste the week as text. The parser reads day headers
(`TUESDAY – PUSH`), section headers (`Cardio`, `Strength`, `Core`,
`Stretching`, `Mobility`), prescriptions (`3 × 10 @ 70 lbs`, including
`per side` and `assistance` suffixes), durations (`25 minutes`), machine
settings (`Resistance 5`), and bullet lists. Anything after a `Goals this week`
heading becomes a collapsible notes panel.

**Log.** Each set gets its own row. Weight and reps are pre-filled as
placeholders from the plan, so you only type when you did something different.
The RPE strip runs 6–10 — matching the scale where 8 means about two reps left
— and fills like a weight stack up to whatever you pick. `‹6` expands to 1–5.
Cardio rows log machine, minutes, and level; stretches are checkboxes.

**Export.** *Copy week summary* produces a plain-text recap of everything
logged, ready to paste back into a coaching conversation.

Once a second week is imported, each exercise shows what that same movement
actually felt like last time — resolved against *that* week's prescribed
weight, not the current one.

## Data

Everything lives in `localStorage` on the device. No account, no server, no
network calls. Clearing Safari's website data wipes it, so *Back up data*
writes a JSON file; pasting that JSON back into the import box restores it.

## Layout

- `index.html` — the whole application: markup, styles, parser, and UI
- `manifest.json`, `apple-touch-icon.png`, `favicon.png` — home-screen install

No build step and no dependencies. Open `index.html` over HTTP to work on it
(`python3 -m http.server`); a `file://` load works too.

## Baking in a starting week

`index.html` has an empty `<script type="text/plain" id="seed">` element. It is
deliberately empty here so no personal training data lives in a public repo —
drop a program into it in a local copy and it will load on first run.
