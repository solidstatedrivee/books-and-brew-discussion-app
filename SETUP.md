# Book club app — setup (about 10 minutes)

You'll need a Google account. Firebase both stores the shared data and hosts the page.

## 1. Create the Firebase project
1. Go to https://console.firebase.google.com and sign in with Google.
2. Click **Create a project** (or **Add project**). Name it something like `silent-woods-club`.
   You can turn Google Analytics off; it isn't needed.

## 2. Turn on Realtime Database
1. In the left menu, open **Build → Realtime Database** and click **Create Database**.
2. Pick the location closest to your club (e.g. United States).
3. Choose **Start in locked mode** and finish.
4. Open the **Rules** tab, delete what's there, paste the contents of `database.rules.json`, and click **Publish**.
   These rules let anyone with the link use the app, but they only accept valid question numbers. Nothing else can be written.

## 3. Get the web config
1. Click the gear icon → **Project settings** → **General**.
2. Under **Your apps**, click the web icon `</>`, give it a nickname, and register it. Skip "Firebase Hosting" for now.
3. Firebase shows a `firebaseConfig = { ... }` block. Copy it and send it to Claude. Claude will paste it into `index.html` for you.
   - Make sure it includes a `databaseURL` line. If it doesn't, copy the URL shown at the top of the Realtime Database page (ends in `firebaseio.com` or `firebasedatabase.app`).
   - This config isn't a secret. It's always visible in a web app's code, and the database rules are what protect your data.

## 4. Put the page online
1. Install the Firebase command-line tool once (needs Node.js): `npm install -g firebase-tools`
2. Log in: `firebase login` (opens a browser). If it later says your login expired, run `firebase login --reauth` in a normal terminal window.
3. From this project folder, run `firebase deploy`. This publishes the page and the database rules.
4. The app is live at https://book-and-brew-discussion-app.web.app. Send that link to the club.
5. After changing questions for a new book, deploy again, then press **Reset** twice in the app to clear the last meeting's progress.

**Easier:** pushing changes to GitHub deploys automatically. The live site updates about a minute later, and you can watch progress on the repo's **Actions** tab. Or just ask Claude to deploy it for you.

## Using it
- **Shuffle** shows a random question that hasn't been discussed yet.
- **Mark discussed** removes the current question and moves on to a new one.
- **Undo** brings back the last question you marked. **Bring back** (in the list at the bottom) restores any discussed question.
- **Reset** needs two taps and puts all the questions back.
- The dot in the top-right corner is green when the screen is live and in sync with everyone else's.
- Keyboard shortcuts: Space = shuffle, D = mark discussed, U = undo.
