# Alpha Zero — iPhone fitness tracker

## Included
- 12-week, five-day training plan based on your established routine
- Strength and cardio logging, session history and load-based PRs
- Weight/waist check-ins and trend charts toward 250 lb
- Progress photos (stored locally in the browser)
- Daily protein and step tracking
- Light/dark theme
- JSON backup and restore, including progress photos
- Offline app shell through a service worker

## Install on iPhone
A Home Screen PWA needs to be served from HTTPS; opening `index.html` directly from Files does not enable service workers or true PWA installation.

### Simple publishing option: GitHub Pages
1. On a computer, sign in to GitHub and create a new public repository named `alpha-zero`.
2. Unzip this package and upload **all files** in the package to the repository's root.
3. In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the HTTPS site.
5. On your iPhone, open the published URL in Safari.
6. Tap Share → Add to Home Screen → Add. Launch Alpha Zero from the new icon.
7. Open it once while online so the offline app shell can be cached.

## Data and privacy
All logs are saved in browser local storage on this device. Progress photos are stored as data in the same local dataset. There is no account, server, cloud sync or analytics. Use Settings → Export backup regularly and save the JSON file to iCloud Drive or Files. On a new device, publish/open the app and use Restore backup.

Important: Safari website-data cleanup, deleting the Home Screen app/site data, or device loss can erase local records. Backups are the recovery method. The app does not automatically sync across devices.

## Notes
- Exercise load tracking records the load entered for each exercise; for dumbbells, consistently record either per-hand weight or combined weight.
- PRs compare the highest entered load, not estimated one-rep max. Keep equipment and form consistent.
- The starting weight defaults to 309 lb and the goal to 250 lb. You can change these in Settings.
- The protein target defaults to 200 g/day and step target to 8,000/day; adjust in Settings.
