# SBAH24 — Sri Balaji Assaying & Hallmark Suite

Static web application for XRF Lab & Hallmarking operations, combined reporting, expenses, and multi-PC cloud sync.

## Live Site
- https://naveenkumar26jan1999-ctrl.github.io/SBAH24/

## Multi-PC Cloud Sync (Firebase)
- Backed by Firebase Authentication (**Google Sign-In**) and **Cloud Firestore** (`sbah24-bec5c`, `asia-south1` / Mumbai, Free Tier).
- Open the site, click **Cloud Sign-In** (top bar) or go to **Security & Settings → Cloud Sync**, and sign in with the authorized owner Google account.
- First sign-in uploads existing `localStorage` data to Firestore; subsequent additions, edits, and deletions sync across all signed-in PCs in real time.
- Access is restricted via `firestore.rules` (single verified owner account; default deny for everyone else).

## Files
- `index.html` — Single-file web application (served directly via GitHub Pages with `.nojekyll`).
- `firestore.rules` — Cloud Firestore security rules.
- `firebase-blueprint.json` — Firestore data model blueprint.
- `.firebaserc` & `firebase-applet-config.json` — Firebase project metadata (`sbah24-bec5c`).
