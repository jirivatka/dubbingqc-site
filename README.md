# Dubbing QC — site

Static landing page + privacy policy for Dubbing QC. No build step, no
dependencies — one stylesheet, two HTML files, local images only.

Live at **https://dubbingqc.com** (registered at Cloudflare Registrar 2026-11-26, DNS in that
Cloudflare account: four `A` records to `185.199.108–111.153` and `www` CNAME to
`jirivatka.github.io`, all DNS only / grey cloud so GitHub issues the certificate;
plus `v=spf1 -all` and `_dmarc` `p=reject` because the domain sends no mail).
The `CNAME` file holds the domain; the old `jirivatka.github.io/dubbingqc-site/`
URLs redirect here, which keeps the 1.0.1 app's update feed URL working.

Content stays in step with `docs/Manual.html` and `docs/DubbingQC.md` in the
app's own repo — the check list and export formats here should match what's
actually shipped.

## Manual + PDF

`manual.html` is a direct copy of the app's `docs/Manual.html` (same design
tokens), wrapped in the site's own nav. `DubbingQC-Manual.pdf` is generated
from it with headless Chrome:

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless \
  --disable-gpu --no-pdf-header-footer \
  --print-to-pdf="DubbingQC-Manual.pdf" "file://$(pwd)/manual.html"
```

Re-run that (and re-copy the source file) whenever the app's manual changes.

## latest.json

A tiny static feed the app polls (at most once a day) to tell a currently-licensed user a newer version exists —
see `UpdateCheckManager` in the app's own repo. Not an App Store/Sparkle-style auto-updater, just a version number
and a link; the app never downloads anything from it. `{"version": "...", "url": "...", "notes": {...}}`.

`notes` (`{"en": [...], "cs": [...]}`) are the release notes. Older apps ignore them; redpixl.dev's daily cron
(redpixl-licensing `src/offline-updates.ts`) puts them in the update email to offline-licence customers, whose Macs
never see this feed.

**On every release: run `scripts/publish.sh` in the app repo** (after `scripts/release.sh`). It uploads the DMG to a
new GitHub Release under the fixed name **`Dubbing-QC.dmg`** plus a versioned copy, waits until
`releases/latest/download/Dubbing-QC.dmg` serves it, then writes this file (English notes from the app's What's New,
Czech typed in) and pushes. Every download link points at `releases/latest/download/Dubbing-QC.dmg`: this file's
`url`, the redpixl.dev account page and the redpixl.dev Dubbing QC page, so none of them change. Bumping `version`
before the release exists would send people to the old build; the script's order prevents that.

## Support forum

`forum/index.html` forwards to the GitHub Discussions at
`github.com/jirivatka/Dubbing-QC-Support` (Issues disabled there — Discussions
only). Same shape as the forums on `blahatasks.app` and `checkpointqc.com`:
publish only `dubbingqc-site`'s own `/forum/` URL, never the raw GitHub link,
so the forum can move later without breaking anything that links to it.
