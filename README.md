# Daybook

A calm, private, mobile-first daily diary for writing notes and adding photos in the exact order your day happens. Built with pure HTML, CSS, and JavaScript — no backend required, all data stays locally on your device.

## Features
- **Interleaved Notes & Photos:** Write a note, add a photo, write another note — everything stays in exact order with subtle timestamps.
- **Append to Today's Entry:** Logging multiple times in a day automatically merges new blocks into that day's card.
- **Auto-Save Drafts:** Switching to your camera or another app won't lose your unsaved entry.
- **3x3 Pattern Lock:** Android-style pattern lock with auto-lock after 2 minutes in the background.
- **Custom Calendar Picker:** Mobile bottom sheet / desktop popover with dots marking journaled days.
- **Installable Mobile App (PWA):** Works offline and can be added to your Android or iPhone home screen.
- **Backup & Restore:** Export and import your entire diary (including compressed photos) as a single JSON file.
- **Light & Dark Mode:** Warm minimalist palette that matches your system preference or toggles manually.

## Push to GitHub & Enable GitHub Pages

```bash
git init
git add .
git commit -m "Initial Daybook PWA"
git branch -M main
git remote add origin https://github.com/Seetharam46/DayBook.git
git push -u origin main
```

Then open your repository on GitHub:
1. Go to **Settings -> Pages**.
2. Under **Build and deployment -> Source**, select **Deploy from a branch**.
3. Choose **main** and **/ (root)**, then click **Save**.
4. Wait ~1 minute and open: `https://seetharam46.github.io/DayBook/`

## Install on Your Phone
- **Android (Chrome):** Open the URL above, tap the **three-dot menu** -> **Add to Home screen** / **Install app** (or tap **Install App** inside the app's Backup menu).
- **iPhone (Safari):** Open the URL above, tap the **Share** button -> **Add to Home Screen**.
