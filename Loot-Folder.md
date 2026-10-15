# The Loot Folder

*A local folder is the library. No cloud, no account, no upload.*

KC-1 used to keep everything inside the app. The loot folder (#1479) moves the library out to a folder you own — desktop-first, living in iCloud Drive if you want it synced. Point the app at the folder once (the PIPELINE row: pick, create, scan) and it stays the library.

## The layout

```text
loot.json            the manifest at the root
images/              stills and source art (inbox/ is the drop zone)
audio/               tracks and envelopes
palettes/            palette files
looks/<name>/        saved Looks, one folder each
sets/                setlists
recordings/          takes
packs/               bundled packs
preferences.json     editable app settings, in plain text
```

Two rules keep it portable:

- **Every reference is loot-root-relative, POSIX-style.** Absolute paths are never stored — move the folder, re-point the app, nothing breaks.
- **One JSON per item.** The index lives in app storage and rebuilds from the folder; the folder is the truth.

## How material gets in

- **Scan** — on launch and on demand, the app walks the folder: classify, dedupe, rename where the canon needs it. A native backend serves the desktop app; a web backend (folder picker) serves Chrome and Edge.
- **SVGs** join the asset pool, as `user:*` material — the shipped canon stays clean (see [Asset Studio](Asset-Studio)).
- **Palette files** join your palette library.
- **Audio** joins the sources — checked by its bytes, not its filename.
- **Watch + rescan** — new files dropped into the folder are picked up; there is no separate import ritual.

## Missing is said out loud

If a file the index expects is gone, the item is **marked missing and the app says so** — it is never silently dropped from the library. Slice 9 (#1584) made that a spoken state, not a quiet gap.

## The known risk

iCloud evicts files it thinks you don't need. An evicted loot file reads as missing until it re-downloads, so the desktop flow runs a **Prepare for Performance** preflight that pins the folder local before a show. The loot folder trades the cloud's convenience for ownership; the preflight is the price, paid once per session.

## Settings live there too

`preferences.json` at the loot root holds editable app settings — including the keeps-shelf sway table when that lane lands. Human-editable, read on launch and rescan; bad values are clamped and the correction is named. No file = shipped defaults.
