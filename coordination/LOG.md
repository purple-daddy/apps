# App pages — log (newest at the top)
## 2026-12-24 18:24 — Accuracy pass on branch claude/trim-1224 (for the Coordinator's review, not live)
- Ten pages brought up to date with the released versions, each statement checked in that app's code: Better Bezos, Evergreen, Good Files, Lanes, Mailroom, Matterleast, Pointer, PowerHouse, ShopPOS, Shotlist. Built locally.
## 2026-12-24 18:18 — Wording pass on branch claude/trim-1224 (for the Coordinator's review, not live)
- Shorter, plainer privacy and support text for 9 apps; what is collected, why, who receives it, how long and how to ask are unchanged. The other 9 read and left as they are. Built locally.
## 2026-12-06 03:22 — P06 merge sweep (audit fix plan)
- Merged `claude/pages-pointer-mbo` (privacy + support pages for iPhone Pointer and Mac Battery Open) into main, merge 04db3be. No conflicts. Static pages, nothing to compile.
## 2026-11-24 23:25 — Jay to-do sweep taking over uncommitted to-do edits on EVERYTHING-JAY-NEEDS-TO-DO.md and LOG.md (untouched since 11-11)
## 2026-11-11 12:35 — Audit helper (read-only audit)
- Wrote AUDIT-2026-11-11.md and updated EVERYTHING-JAY-NEEDS-TO-DO.md. 32 URLs 200, live matches repo; main finding: pages last verified 10-23/10-29, apps changed a lot since.
## 2026-10-29 21:27 — Standby 28 (App Store listings; Coordinator said fix and push)
- Updated six pages to the current builds, each re-read against the app's code by a subagent: mac-battery (now "PowerHouse – Battery & Notch"; Storage, Dictation, Convert, Lanes only in the direct-download Mac build), better-amazon ("Better Bezos"; logs stay on device without a tracker), shoppos ("Green Phoenix-ShopPOS"; amounts in optional admin push alerts go through Apple), shotlist (link fetch removed; coordinates go to Apple for the current city), precinct-2008 (build 5: Notable people, Notes, checkboxes), and new car-mode. Status stays "TestFlight beta" everywhere.
- Unverified (left as written): Erase All Data vs Files backup copies (Shotlist), Clementine converter network use (PowerHouse), tracker/ntfy server side (Better Bezos), live sale-alert server code (ShopPOS).
- When the App Store builds show the Developer tools row (house rule §9), each page's hidden-portal wording needs a re-check.
## 2026-10-23 21:28 — Standby 09 (Precinct 2008)
- Added Precinct 2008 (privacy + support) from a code-verified fact sheet, reviewed (4 corrections). Then updated for the app's commit d074c70: optional Face ID/passcode lock (off by default), Remove from roster now really deletes (8 s undo; older backups still hold the person), no school contact in the bundle, privacy manifest. Note: d074c70 was local in the app repo when I wrote this; if it is not in the TestFlight build, re-check the page against what actually ships.

## 2026-10-23 04:17 — Standby 09
- Built the generator and 14 apps' content from fact sheets (subagents read each app's code; sheets in _workspace/app-privacy-facts/). Content leak-grep clean.
