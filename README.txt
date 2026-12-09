NAVIGATOR AI — FUNCTIONAL PWA PROTOTYPE v0.3

WHAT IS INCLUDED
- Dashboard with statistics from the embedded original 1,406-round history
- Recent multiplier chart and distribution
- AI Engine page: latest category sequence, historical matching support, observed rate, baseline comparison
- Chronological holdout diagnostics using earlier rounds only for each evaluated result, including comparison of flagged hit rate against the holdout baseline
- Pattern Lab with configurable 2/3/4-round categories and minimum support
- Add observed rounds; changes persist in this browser/device
- CSV import/export, search, pagination, restore original dataset
- Installable PWA and offline cache after HTTPS hosting and first successful load

IMPORTANT LIMITATION
Navigator AI does not know or access the crash game's internal random-number generator. Historical patterns cannot reliably predict independent future outcomes. The engine is a statistical research tool, not a betting signal, guarantee, or financial advice. The backtest is diagnostic and can be affected by random variation, data quality, and changing conditions.

OPEN LOCALLY
Extract the ZIP. Open index.html in a browser for a basic preview. Browser restrictions mean service-worker caching and install-to-home-screen require hosting over HTTPS.

PUBLISH AND INSTALL ON ANDROID
1. Create a public repository named navigator-ai-app on GitHub.
2. Upload all files in this folder to the repository root.
3. Open repository Settings → Pages. Choose Deploy from a branch, select main and /(root), then Save.
4. Open the HTTPS Pages address in Chrome on Android.
5. Use Chrome menu ⋮ → Add to Home screen (or Install app).

DATA SAFETY
Changes are stored in localStorage on the browser/device used. Export CSV periodically as a backup. Clearing browser storage may remove local changes. This is not cloud-syncing data between devices.
