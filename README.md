# Positive Thoughts

A gentle Android app with a thought for every day, today's news, things to read,
four-panel manga, a breathing exercise, calm games, small-business ideas, a
gratitude jar and your saved favourites. A little pink creature greets you with
a new three-word hello each day.

## Install it on your phone

1. On your Android phone, open this repository's **Releases** page and tap
   **Positive Thoughts (latest)**.
2. Download **PositiveThoughts.apk** and open it.
3. If Android asks, allow your browser to install apps from this source, then tap **Install**.

Each time the code on `main` changes, GitHub builds a new APK automatically
(see the **Actions** tab). Installing a newer APK updates the app and keeps your
saved thoughts, jar and ideas.

## News

The app reads `www/news.json` from this repository whenever it opens, so
updating that file updates the news on every phone, with no new APK needed.
The copy built into the app is used when there is no internet.

## How it is built

- `www/` holds the whole app: one `index.html` plus `news.json`.
- [Capacitor](https://capacitorjs.com/) wraps it as an Android app (`android/`).
- `assets/` holds the icon and splash images; `npm run icons` regenerates them.
- `.github/workflows/android.yml` builds the APK and publishes it as a release.

## Signing and safety

The app asks Android for one permission only: internet access. It cannot read
contacts, photos, files, messages, location, camera or microphone.

Releases are signed with a private key that is kept in this repository's GitHub
secrets (`SIGNING_KEY_BASE64` and `SIGNING_PASSWORD`), never in the code, so
nobody else can make an update that installs over your copy. Keep your own
backup of that key: without it, a new build cannot update the installed app.
