# NEX•US OSINT Command Center — elite edition

A NEXperimental desk for the public record.

**Live:** https://antmanthepro.github.io/nexus-osint-command-center/

The original's neon look with the local edition's working parts: a
directory of 36 public OSINT resources in 6 categories, with desks
(saved pin sets), per-resource notes, a CSV export, and a desk-lock
gate. Everything is saved in your browser. There is no server, no
account, and no network call except the font files.

## What it is

- **Directory** — 36 real public resources, observed Oct 17, 2026:
  01 Infrastructure & Surface (8), 02 Identity & Credential Recon (4),
  03 IMINT & Geolocation (7), 04 Link Analysis & Threat Intel (9),
  05 Archives & Provenance (3), 06 Public Records (5).
- **Board** — browse by category, search (Ctrl/Cmd+K or `/`), pin tools.
  The board is a neon card grid now: every category has its own accent
  color, and the filter pills cover all six categories.
- **Index** — the same directory as a table, with Access and Sort filters
  and a CSV export (`nexus-osint-directory.csv`).
- **Vault** — a shell script (`nexus-vault.sh`, copy or download) that clones
  or updates the six public source repositories into a folder you choose.
- **Doctrine** — the rules for using the public record, and where to stop.
- **Desks** — name a desk from your current pins and save the set. Open a
  desk to filter the directory to just its tools.
- **Session** — a timer counts up from the moment you unlock, next to a
  pulsing LIVE badge. The timer measures the session only; it is not a
  feed and nothing is logged. The particles drifting behind the desk are
  decoration, not signal.

## What it is not

Not a scanner, crawler, username hunter, or case system. There is no target
field. It does not query targets, run scans, or crawl anything. Opening a
site happens in your browser, on that site's own terms. A username or
registry hit is a lead, not an identity.

## How to use it

Open `index.html` in a browser, or serve the folder (`python3 -m http.server`)
and open `http://localhost:8000/`. No build step, no install.

- The desk boots locked. Enter the passphrase and choose **Unlock desk**,
  or choose **Open as observer** for a read-only look (no passphrase).
- **Terminate** in the header locks the desk again and stops the timer.
- Click a resource card to open its dossier: status, source, link check,
  boundary, the official site link, pin toggle, and a desk note.
- Pin tools, write notes, save desks — all of it is written to localStorage
  immediately and survives a reload.

## Where your stuff lives

All state is in one localStorage key: `nexusOsintState_v1`

```json
{ "pins": ["shodan"], "notes": { "shodan": "…" }, "desks": [{ "id": "…", "name": "…", "toolIds": ["…"] }] }
```

A fresh load starts empty — zero pins, zero notes, zero desks. Nothing is
seeded and there is no demo data. If the stored JSON is ever corrupt, the
desk boots empty and logs it instead of crashing. If the browser blocks
storage entirely, the desk falls back to memory and shows a yellow banner
saying saving is unavailable.

## The lock

The desk lock is local only. It is not authentication, and nothing is
logged. The passphrase is checked in your browser as a SHA-256 hash — the
passphrase itself is never stored anywhere in this folder. To change the
passphrase, replace the `PASS_HASH` constant in `index.html` with the
SHA-256 of the new passphrase.

## What changed from the local edition

The data, the lock, the storage, and every feature are the same — only the
skin changed. The copper accent is gone; the neon green / cyan / pink /
yellow identity from the original live build is back, with the drifting
particle field, the gradient NEX•US wordmark, the session timer, the LIVE
badge, and the filter pills. All six categories stay reachable. The two
categories the original never had (Archives, Public Records) got their own
accents, violet and rose. The particle canvas is sized for high-density
screens and stays off entirely when the browser has no 2D canvas. The
fonts are JetBrains Mono for the neon display type and IBM Plex Sans for
body copy.

## Files

- `index.html` — the whole app, single file (data baked in, Oct 17, 2026 vintage)
- `manifest.json` — installable-app manifest
- `favicon.ico`, `favicon-192.png`, `favicon-512.png`, `apple-touch-icon.png` — icon set

## Fine print

*Easter egg: click the "NEX•US" wordmark in the header three times and the
desk gremlin will speak. It has filed zero reports about anyone, and it is
very proud of that.*
