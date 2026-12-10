# 30 күндік марафон — phone app

A phone app (PWA). It is hosted free on GitHub Pages. All data is saved in Firebase (free).

## Files

| File | What it is |
|---|---|
| `index.html` | the app |
| `config.js` | **your Firebase keys and your owner ID go here** |
| `firestore.rules` | security rules, you paste them in Firebase |
| `sw.js`, `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` | make it a phone app |

---

## Step 1. Make Firebase (about 10 minutes)

1. Go to https://console.firebase.google.com and log in with Google.
2. Click **Create a project**. Name: `marathon`. You can turn off Google Analytics. Click **Create**.
3. Left menu → **Build → Authentication** → **Get started** → **Sign-in method** → **Anonymous** → turn on **Enable** → **Save**.
4. Left menu → **Build → Firestore Database** → **Create database** → choose a location (for example `eur3`) → **Start in production mode** → **Create**.
5. In Firestore, open the **Rules** tab. Delete everything. Paste all text from `firestore.rules`. Click **Publish**. (You change `OWNER_ID` later, in Step 4.)
6. Click the gear ⚙ (top left) → **Project settings** → at the bottom, **Your apps** → click the web icon **`</>`** → name: `marathon` → **Register app**.
7. You see `const firebaseConfig = { apiKey: "...", ... }`. Copy these 6 values into `config.js` (replace every `PASTE_HERE`).

> The Firebase `apiKey` is not a secret. It is OK to put it on GitHub. The rules protect the data.

## Step 2. Put it on GitHub

1. Go to https://github.com/new. Name: `marathon`. Choose **Public**. Click **Create repository**.
2. Click **uploading an existing file**. Drag ALL files from this folder. Click **Commit changes**.
3. Go to **Settings → Pages**. Under **Branch** choose `main` and `/ (root)`. Click **Save**.
4. Wait 1–2 minutes. Your link: **https://botashik.github.io/marathon/**

## Step 3. Add to the phone home screen

**Do this BEFORE you join**, because on iPhone the home-screen app and Safari keep different data.

- **iPhone:** open the link in **Safari** → Share button ⬆ → **Add to Home Screen** → **Add**.
- **Android:** open the link in **Chrome** → menu ⋮ → **Add to Home screen** (or **Install app**).

Then open the app from the new icon and join (name + package).

## Step 4. Make yourself the owner (admin tab 🔒 Сандар)

1. In the app, tap your name at the top. At the bottom you see **Сіздің ID**. Tap 📋 to copy it.
2. In `config.js`, put it in `ownerId: "..."`. Upload `config.js` to GitHub again (replace the old one).
3. In Firebase → Firestore → **Rules**, replace `OWNER_ID` with your ID. Click **Publish**.
4. Close and open the app. Now you see the 🔒 tab with real numbers and CSV export.

## Send to friends

Send them the link and tell them: **first "Add to Home Screen", then open the icon and join.**

---

## Good to know

- **Old data does not move.** What people saved in the Claude page stays there. In this app everyone starts again.
- **Login is per phone.** If someone deletes the app or clears browser data, their old progress is lost from their phone (you can still see it in the admin table). They must join again.
- **Works offline.** Changes are saved on the phone and sent when internet comes back.
- **Updating the app:** after you change files on GitHub, open `sw.js` and change `marafon-v1` to `marafon-v2` (then v3…). Phones get the new version after 1–2 openings.
- **Free:** Firebase free plan is more than enough for 20 people.
