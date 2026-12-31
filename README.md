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

## Key Features
- **XRF Assaying & Hallmarking Registers**: Isolated registers (`HALLMARK`, `MBS`, `MBS DIES COIN` Always Non-Payment, `MBS DIES JEWELLERY`, simplified `XRF Test`), live weight tracking, and exact `G7`/`B19` certificate print highlighting.
- **Cash & UPI Wallet**: Live Cash, UPI, and Bank balances, UPI → Hand Cash withdrawals, and Owner handover ledger with date tracking.
- **Data Analytics & Quality Intelligence**: Gold vs Silver weight trends, purity distribution histogram, payment mode mix, Top 10 Customers leaderboard, Staff QC matrix (`Tested By`), anomaly detection (data typos, out-of-range serials, low purity, reading spread, dues aging), and multi-sheet Excel export.
- **Appearance**: Light (*Warm Alabaster & Sovereign Emerald*) and Dark (*Obsidian Vault & Burnished Gold*) themes with OS-preference sync; printed certificates stay pure white.
- **Security & Protection**: Security Protection Scorecard, 6+ digit non-trivial PIN policy, OWASP 600,000-iteration PBKDF2-SHA256 hashing (PINs + AES-256-GCM backups, backward-compatible with legacy hashes and auto-upgrade on login), progressive lockout backoff (30s → 60s → 120s → 300s), SHA-256 hash-chained audit log, hardened CSP (`object-src 'none'`, `base-uri 'none'`, `form-action 'none'`), `<meta name="referrer" content="strict-origin-when-cross-origin">`, zero `innerHTML`/`outerHTML`/`eval` sinks, control-char stripping & `maxlength` caps, sanitized console logs, Firestore Delete Protection, and non-spoofable `updatedByUid` Firestore rules.

## Files
- `index.html` — Single-file web application (served directly via GitHub Pages with `.nojekyll`).
- `firestore.rules` — Cloud Firestore security rules.
- `firebase-blueprint.json` — Firestore data model blueprint.
- `.firebaserc` & `firebase-applet-config.json` — Firebase project metadata (`sbah24-bec5c`).
