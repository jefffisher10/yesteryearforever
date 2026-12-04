# Rei 礼

Respect, gratitude, the bow. A small morning and evening check-in for calm evenings, with a year of messages that unwrap one night at a time.

## What's in here

- `android/`: the Android app project. It's a WebView shell, same idea as the Run Tracker. The whole app is one page at `android/app/src/main/assets/index.html`.
- `index.html`: the same page, for trying Rei in a desktop browser.

## Install on the Pixel

1. Open the `android` folder in Android Studio (File → Open).
2. Let Gradle sync. The first sync downloads the Android build tools, so it takes a few minutes.
3. Plug in the Pixel with USB debugging on, then press Run ▶.

The app shows up as **Rei**, with a gold ensō icon.

## Good to know

- **Your data stays on the phone.** Nothing leaves the device: no accounts, no internet.
- **One evening nudge:** at about 7:30 pm every day, Rei sends one notification: *🎁 Tonight's message is ready.* Tap it to open the app. On first launch, Android asks permission to send notifications. Say yes. To change the time, edit `NUDGE_HOUR` and `NUDGE_MINUTE` at the top of `EveningNudge.java` and press Run again.
- **Backups:** Patterns → *Save backup* writes a dated `.json` file to your Downloads folder. *Restore* reads it back. A restore merges with what's already on the phone and never overwrites it.
- **Reinstalling over the top keeps your data.** Uninstalling the app deletes it, so save a backup first.
- **The messages are scrambled inside the page** so future nights stay a surprise, even if you go poking around in the code. 🎁 If you want to change one, ask Claude: it can unscramble, edit, and rebuild the page.
- **Messages repeat by calendar date,** so each one returns on the same day next year.
- **The weekly quality rotates** patience → kindness → helping others → grace → humility → intellect, starting Monday, November 30, 2026.
