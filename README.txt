# Diet & Weight Tracker PWA

## Included
- `index.html`: your tracker (daily, weekly, monthly, diet plan)
- `manifest.webmanifest`: installable app metadata
- `sw.js`: offline app-shell cache
- `icons/`: Android app icons

## Important: installation requires HTTPS
A downloaded HTML file opened with `file://` cannot be installed as a PWA.
Upload the contents of this folder to a static HTTPS host (for example GitHub Pages).
Open the resulting HTTPS address in Chrome on Android, then use Chrome menu > Install app
(or Add to Home screen).

## Data file
The tracker continues to use the JSON file you select/create. Browser file permissions
may need to be re-authorized after some time or after reinstalling/clearing browser data.
Keep periodic JSON backups.
