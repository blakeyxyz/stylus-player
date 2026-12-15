# Stylus for Discogs (Chrome, Manifest V3)

Load once: `chrome://extensions` → Developer mode → Load unpacked → this folder. After each update press Reload on the Stylus card, then refresh open Discogs tabs.

No setup: record data, wantlist adds, ratings and your owned / wantlist status all use your signed-in discogs.com session (the same requests discogs.com makes). No token or keys.

- Dig: the small square next to each record (right of the title in tables, end of the year line on cards). Click again to jump to it. "Add page" (bottom right) adds every record on the page once.
- Panel: ← → records, ↑ ↓ tracks, Space play/pause, A add, S skip, I skip intro. The list icon (top right, position / total) opens the digging list.
- Add = Discogs wantlist (configurable). Skip only skips. Star = your 1–5 Discogs rating (what your wantlist's Rating column shows).
- "?" = about 15 similar records (Discogs recommendations + same styles/genre, label and artist, all years), inserted after the current record.
- Player modes (Settings): In this panel (default; instant, no clicks, YouTube may show its own ads) or In a Discogs tab (your ad blocker applies; Chrome needs one click on that page before it plays sound).
- Digging log (book icon): history in IndexedDB with search, tags, notes, CSV/JSON export.
