# SBAH24 — Sri Balaji Assaying & Hallmark Suite

Static web application for XRF Lab & Hallmarking operations, combined reporting, expenses, and multi-PC / multi-email real-time cloud sync.

## Live Site
- https://naveenkumar26jan1999-ctrl.github.io/SBAH24/

## Multi-PC & Multi-Email Cloud Sync (Firebase)
- Backed by Firebase Authentication (**Google Sign-In**) and **Cloud Firestore** (`sbah24-bec5c`, `asia-south1` / Mumbai, Free Tier).
- **Owner PC**: Click **Cloud Sign-In** (top bar) or **Security & Settings → Cloud Sync** and sign in with the primary owner Google account.
- **Other PCs / Different Gmail IDs**: As the owner, open **Security & Settings → Cloud Sync → Authorized Sync Emails**, add any other Gmail ID (e.g. `office@gmail.com`), and click **+ Allow Email**. That PC signs in once with its own Google email and automatically syncs the exact same live SBAH24 workspace both ways in real time.
- **Revoke Access**: Click **Remove** beside any email at any time.
- Access is strictly enforced by `firestore.rules` (owner-managed allowlist, verified Google Sign-In only, default deny for everyone else). Only the owner account can modify **Authorized Sync Emails** and **PIN Lock / Security Settings** (`sbah_meta/sec`).

## Files
- `index.html` — Single-file web application (served directly via GitHub Pages with `.nojekyll`).
- `firestore.rules` — Cloud Firestore security rules.
- `firebase-blueprint.json` — Firestore data model blueprint.
- `.firebaserc` & `firebase-applet-config.json` — Firebase project metadata (`sbah24-bec5c`).
