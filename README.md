# Form CAC-DAAP 01 — Destination Airport Analysis Worksheet

Online version of Clipper Aviation's pre-flight landing analysis worksheet (CAC DAAP (C049) Rev 0, King Air B300).
Single static page, no backend. Runway data, wind components, planning standard, Landing Factor, factored distances and the time-of-arrival check are computed in the browser; the completed worksheet is sent to dispatch by the pilot's own mail app (share sheet or mailto) or downloaded as a PDF.

## Deploy on GitHub Pages
1. Repository → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.
2. The app is served at `https://<owner>.github.io/<repo>/`. On an iPad, open it in Safari → Share → **Add to Home Screen** to install it as an app.

## Files
- `index.html` — the whole app (HTML, CSS, JS). Edit airport data, pilot roster, tail numbers and the dispatch address at the top of the script block (`AP`, the pilot `<select>` options, `reg`, and `dispatch@clipperaviation.com`).
- `manifest.json`, `icon-64/180/192/512.png` (Clipper mark with DAAP) — favicon and home-screen install.
- jsPDF loads from cdnjs for the PDF export.

## Data stored on the device
Saved pilot times, cc addresses, the last aircraft and an unsent draft live in the browser's localStorage only. Nothing is sent anywhere until the pilot shares or mails the worksheet.

The program document (Rev 0) governs where it and this page differ. Performance data of record: AFM and the ForeFlight Runway Analysis summary.
