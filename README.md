# Resurvey Field Diary

Offline-first mobile web app for Licensed Surveyor LPM records.

## Deploy
Upload all files in this folder to the root of a GitHub repository. In **Settings → Pages**, choose deploy from the `main` branch and `/ (root)`. Open the HTTPS Pages URL in Android Chrome and choose **Add to Home screen** or **Install app**.

## Included
- Auto-suggested sequential LPM number
- Owner name, survey number and extent in square metres
- Live conversion to decimal acres and acres + guntas
- Created timestamp on save and updated timestamp on edit
- Search, edit, delete, daily totals
- CSV export for Excel and JSON backup
- Local browser storage and service-worker offline cache

## Important
Data is stored only in this browser on this device; no cloud sync. Back up JSON regularly, especially before changing phones or clearing browser data. Conversion: 1 acre = 4,046.8564224 m²; 1 gunta = 101.17141056 m²; 40 guntas = 1 acre. This is a personal record-keeping tool, not an official government resurvey/GNSS application.
