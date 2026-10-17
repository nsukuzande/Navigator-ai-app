NAVIGATOR AI — PWA PROTOTYPE v0.1

WHAT IS INCLUDED
- Dashboard with statistics from your 1,406 original rounds
- Recent multiplier chart and distribution
- Add an observed round; data is saved in this browser/device
- Import a CSV and export current data
- Search and browse round history
- Category pattern review with training/test split and minimum support
- Offline cache once hosted and opened online once

IMPORTANT
This is a historical analysis tool, not a reliable predictor of future crash-game results. It does not guarantee betting outcomes. Pattern analysis is statistical and historical only.

OPEN LOCALLY
Extract the ZIP. You can double-click index.html on a computer for a basic preview. Browser restrictions mean service-worker offline caching and install-to-home-screen require hosting over HTTPS.

PUBLISH SO IT CAN BE INSTALLED ON ANDROID
1. On your phone or computer, sign in to GitHub and create a new public repository named navigator-ai-app.
2. Upload every file in this folder (index.html, app.js, data.js, style.css, manifest.json, sw.js, icon.svg, README.txt).
3. Open the repository Settings → Pages. Choose Deploy from a branch, select main and /(root), then Save.
4. Wait for GitHub Pages to provide the HTTPS website address. Open it in Chrome on Android.
5. Use Chrome menu ⋮ → Add to Home screen (or Install app).

DATA
The original multiplier history is embedded in data.js so the app does not need a separate upload to display your initial 1,406 rounds. Changes are saved in localStorage on the device/browser used. Export CSV periodically if you want a backup. Clearing browser storage may remove locally saved changes.
