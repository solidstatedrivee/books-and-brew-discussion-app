# Books & Brew — book club question shuffler

A single-page web app for book club discussions. It shows one question at a time, lets anyone mark questions as discussed, and keeps every open screen in sync in real time through Firebase Realtime Database.

## Files
- `public/index.html` — the whole app: markup, styles, the questions (currently 10 + a bonus for *The Five People You Meet in Heaven*) and the logic. No build step.
- `database.rules.json` — Realtime Database security rules. They allow public read/write under `/club`, but only valid question numbers.
- `firebase.json` / `.firebaserc` — Firebase CLI config (hosting + rules, default project).
- `SETUP.md` — step-by-step setup for the owner.

Live at https://book-and-brew-discussion-app.web.app

## How it works
- The shared state lives at `/club` in this shape: `{ current: <1–10 | null>, discussed: { "q12": <timestamp>, ... } }`.
- Every button runs a pure function (`actions.shuffle / mark / undo / restore / reset`) inside a Firebase `runTransaction`, so two people clicking at the same moment won't conflict.
- Undo restores the discussed question with the most recent timestamp.
- If `FIREBASE_CONFIG` in `index.html` has no `databaseURL`, the app runs in preview mode, with changes on the local screen only.
- The Firebase JS SDK (v11.0.2) loads from the gstatic CDN, so nothing needs installing.

## Run locally
Open `public/index.html` directly, or serve the folder:

```
npx serve public        # or: python3 -m http.server -d public 8000
```

## Deploy
Pushing to `main` deploys automatically (see `.github/workflows/deploy.yml`; progress on the repo's **Actions** tab). To deploy by hand:
```
npm install -g firebase-tools   # once
firebase login                  # once, or `firebase login --reauth` if it expires
firebase deploy                 # publishes hosting + database rules
```

## Changing the questions
Edit the `QUESTIONS` array in `index.html`. If the number of questions changes, also update the two limits (currently `10`) in `database.rules.json` (the `current` range and the `$q` regex).
