# SBAH24 — Sri Balaji Assaying & Hallmark Suite

Static web application for XRF Lab & Hallmarking operations, combined reporting, expenses, and backup management.

## Live Site
- https://naveenkumar26jan1999-ctrl.github.io/SBAH24/

## Notes
- Entry point: `index.html` (served directly via GitHub Pages with `.nojekyll`).
- Application data is stored locally in the browser (`localStorage`) per origin (`file://` and `https://naveenkumar26jan1999-ctrl.github.io` maintain separate browser storage). Use encrypted backup/restore (`.sbah.enc`) inside **Security & Settings** to move data between devices or origins.
- Firebase Web SDK (`firebase-app` & `firebase-analytics`) is initialized for analytics. Keep API key restrictions (HTTP referrers & allowed APIs) configured in Google Cloud Console.
