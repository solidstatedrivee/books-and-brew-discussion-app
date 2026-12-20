# CLAUDE.md

Context for working on this project. Read this first.

## What this is
A real-time discussion-question shuffler for a book club. The group is currently reading *The Five People You Meet in Heaven* by Mitch Albom. The app shows one question at a time from a fixed list of 10. Once all 10 are discussed, a bonus question (`BONUS`) is shown. It is derived in `render()` from `remaining === 0`, is not stored, and is not in the shuffle pool; Undo leaves it. Anyone with the link can shuffle, mark a question as discussed, undo, bring a question back, or reset. Every open screen stays in sync live.

**Users:** book club members on phones and laptops, often with one screen shown to the room. **None of them have accounts.** The app must stay usable with no sign-in. That's why it uses Firebase rather than a login-based host.

## Stack
- **One static file:** `public/index.html` holds the markup, CSS, question data and JS (an ES module). There is no build step, no bundler, no framework and no `package.json`.
- **Firebase Realtime Database** holds the shared state and pushes updates over WebSockets. The Firebase JS SDK **v11.0.2** is loaded with dynamic `import()` from `https://www.gstatic.com/firebasejs/...`, so nothing is installed locally.
- **Hosting:** Firebase Hosting at `https://book-and-brew-discussion-app.web.app`. `firebase deploy` publishes both the site and the database rules. (Netlify was the original plan but was dropped in favour of Firebase only.)
- **Firebase project:** `book-and-brew-discussion-app` (database URL: `https://book-and-brew-discussion-app-default-rtdb.firebaseio.com`).

## Files
| File | Purpose |
|---|---|
| `public/index.html` | The whole app |
| `database.rules.json` | Realtime Database security rules (public, but checks the data's shape) |
| `firebase.json` | Firebase CLI config: hosting serves `public/`, plus the rules file |
| `.firebaserc` | Default Firebase project id |
| `SETUP.md` | Non-technical setup steps for the owner (Firebase console + Firebase Hosting) |
| `README.md` | Short developer overview |

## Layout of the script in `index.html`
The script is split into numbered sections, each marked with a comment banner:
1. **`FIREBASE_CONFIG`**: the web config. Its values are public by design; the database rules are what protect the data. If `databaseURL` is missing, the app runs in **preview mode** (local state only, with an orange status dot).
2. **`QUESTIONS`**: an array of `[sectionKey, text, optionalCharacterLabel]`. These are mapped to `{ n, section, who, text }`, where `n` is the 1-based original number. The order matters, because each question's number is its position in the array.
3. **State + actions**: pure functions that take the old state and return the new one (`actions.shuffle | mark | undo | restore | reset`), plus `normalize()` (cleans up raw DB data) and `toStored()` (turns state into what's written to the DB).
4. **Render**: `render()` rebuilds the whole UI from `state` every time.
5. **Backend**: `connect()` loads Firebase, subscribes with `onValue`, and replaces `apply` so changes go through `runTransaction`.
6. **Controls**: button handlers and keyboard shortcuts (Space shuffle, D mark discussed, U undo). Reset takes two taps; the first tap arms it for 4 seconds.

## Data model
Everything is stored at the single path `/club`:
```json
{ "current": 12, "discussed": { "q3": 1764340000000, "q12": 1764340100000 } }
```
- `current` is the number (1–10) of the question on screen, or absent/null when none is shown.
- `discussed` maps `"q<n>"` to the time (ms) it was marked. **Undo removes the entry with the newest timestamp.** There's no separate undo stack.
- Keys are `q<n>` rather than array indices, because Firebase turns objects with numeric keys into arrays.
- `toStored()` returns `null` for a fully empty state, which deletes `/club`.

## Invariants and conventions
- **Every change goes through `apply(fn)`**, where `fn` is a pure `state -> state` function. With Firebase connected, `apply` runs `fn` inside `runTransaction`, so two people clicking at once can't overwrite each other. Don't write to the DB with `set()`/`update()` directly.
- `fn` can run more than once (transactions retry, and the first run may see `null` before the server value arrives). Keep actions pure apart from `Math.random()` and `Date.now()`.
- Always pass DB data through `normalize()`. It's shared, untrusted input.
- Put data on the page with `textContent` / `createElement`, never by inserting text into `innerHTML`. Question text and anything read from the DB must never be treated as markup.
- Shuffle never picks the question already on screen when another one is left. Mark discussed moves straight to a new random question.

## Security rules (`database.rules.json`)
- Root is closed. `/club` is open to everyone for reading and writing (there are no accounts).
- `current` must be a whole number from 1 to 10. Each `discussed/$q` key must match `q1`–`q10`, and its value must be a number. Any other child of `/club` is rejected.
- **If the number of questions changes**, update the max (now `10`) in `current`'s rule and the `$q` regex. Then republish the rules, either in the console or with `firebase deploy --only database`.
- Known trade-off: anyone with the link can change the state. A shared passcode was discussed and put off. If it's added, keep in mind that client-side checks alone don't stop direct writes. Real enforcement needs something like Firebase Anonymous Auth plus a rule check, or a passcode-named path.

## Design
The owner asked for minimal dark mode: dark grey background (`#1f1f1f`), light grey text (`#d6d6d6`), system sans-serif fonts, no decoration. The colours are CSS variables in `:root`. Question text is large (`clamp(24px, 4.2vw, 40px)`) so it can be read on a shared screen. Below 560px the buttons become a two-column grid. Keep it restrained.

## Running and testing
- Open `public/index.html` directly, or run `npx serve public` / `python3 -m http.server -d public 8000`.
- To test sync, open two windows side by side. The status dot is green with "Live" when connected.
- No test suite exists. The action logic was checked once with a throwaway Node script that pulled the script out of the HTML, imported the pure functions, and confirmed that marking all questions never repeats a question, undo restores one, reset empties the state, and shuffle never repeats the current question. If the logic grows, consider moving it to `public/logic.js` (an ES module imported by the page) so it can be tested properly.
- **Testing against the live DB changes what everyone sees.** Use preview mode (blank out `databaseURL`), or a separate path or project, when experimenting.

## Deploy
- **Automatic:** pushing to `main` on GitHub (`solidstatedrivee/books-and-brew-discussion-app`, private) runs `.github/workflows/deploy.yml`, which deploys hosting + rules. It only runs when `public/**`, `database.rules.json`, `firebase.json`, `.firebaserc` or the workflow change (docs-only pushes skip it); it can also be run by hand from the Actions tab. Auth is the `github-action-…` service account (roles: Firebase Hosting Admin + Firebase Realtime Database Admin), with its key stored only as the repo secret `FIREBASE_SERVICE_ACCOUNT_BOOK_AND_BREW_DISCUSSION_APP`. Never commit key files.
- **Manual:** `firebase deploy` (project comes from `.firebaserc`). This deploys the hosting and the rules. Needs `firebase-tools` installed globally and a valid login.
- If the login has expired (401 / "Failed to get details for project"), the owner must run `firebase login --reauth` in their own terminal. It's interactive, so it fails when run through Claude Code's `!` prefix.

## Possible future work (not requested yet)
- Swap in questions for the next book (maybe loaded from a JSON or markdown file, with a book picker or one `/club/<book>` path per book).
- An optional passcode (see Security rules).
- Show who else is connected, using a `/presence` path with `onDisconnect`. This needs a new rules entry.
