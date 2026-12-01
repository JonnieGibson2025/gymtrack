# GymTrack

A personal gym app for The Gym Group, Selly Oak: workout logging, routines, automatic progression, %1RM, PRs, muscle volume, body stats, a baseline strength test, animated free-weight demos, and weekly check-ins with Claude (copy and paste, no API).

It runs as a web app installed to the iPhone Home Screen. **All workout data stays on the phone.** Nothing is sent anywhere, and this repository only holds the app itself.

## Put it online (GitHub Pages)

1. Create a **public** repository called `gymtrack`.
2. Upload every file in this folder (`index.html`, `manifest.webmanifest`, `sw.js`, the `icon-*.png` files, `favicon.png` and this README), then **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then **Save**.
4. After a minute or two the app is at `https://YOUR-USERNAME.github.io/gymtrack/`.

## Install on iPhone

1. Open that address in **Safari**.
2. Tap **Share → Add to Home Screen → Add**.
3. Open GymTrack from the Home Screen. It runs full screen and works offline.

## Move your data in

1. In the old copy of the app: **Claude tab → Save full backup**.
2. In the installed app: **Claude tab → Restore backup**, then choose that file.

## Updating

Upload the changed files to the repository again, overwriting the old ones. The phone picks up the new version the next time the app opens with signal. Your data is not affected.

## Backups

Data lives only on the phone, so deleting the app deletes it. The Home tab reminds you weekly: tap **Back up now** and save the file to Files or iCloud Drive.
