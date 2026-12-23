# Fellowship welfare register
## Setup
1. Firebase console: create a project, add a Web app, turn on Authentication (Email/Password) and Firestore (production mode).
2. Firebase settings live in `config.js`.
3. Paste `firestore.rules` into Firestore > Rules and publish.
4. Authentication > add users. Then in Firestore create `users/<their UID>` with field `role` = `admin` or `viewer`.
5. GitHub: keep index.html at the top of the repo. Settings > Pages > Deploy from a branch > main, / (root).
6. Firebase Authentication > Settings > Authorized domains: add fullgospelchurchkizito.github.io.

## Excel rules
- Sheets: Members, Cases, Payments. Do not rename headings.
- Dates: YYYY-MM-DD. Phone: 07XXXXXXXX.
- Status: PAID, SKIP, FINE or OLD. PAID and FINE need the M-Pesa code in Ref.
- OLD = marked paid in the paper book, no code (2026 and earlier). Year = year of the case.
- One M-Pesa code covering two cases: enter CODE_1 and CODE_2.

## Fixing a wrong payment
In the Firestore console add `void: true` to that payment, then enter it again.

Never commit real names, phone numbers or statements to GitHub.

## Install
Open the site link and tap **Install app**. Records need internet.
