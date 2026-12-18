# Changelog

All notable changes to Vexium are documented here. Dates are local release
dates.

## 0.2.0 — 2026-12-18

### Rebrand and interface

- Rebranded the display identity from Mod Shelf to **Vexium**: launcher label,
  wordmark, icons, About/Privacy/Licenses text, notifications and User-Agent.
  The package name (`com.boo271.modshelf`) and on-device storage directory are
  unchanged so existing installs keep their data.
- New dark interface with three tabs — **Browse**, **Library**, **Settings** —
  and a downloads pill above the tab bar instead of a permanent queue tab.
- Browse: search field with paste-link action, flat sort row (Popular, Recent,
  Top rated, Most subscribed, Collections), active-filter chips, skeleton
  loading, empty/error states with retry.
- Item and collection detail screens: hero cover, metadata, tags, expandable
  description, required/linked item toggles, sticky download button, overflow
  menu (open on Steam, copy Workshop ID, share).
- Downloads sheet with per-task progress, pause/resume, retry, reorder, remove
  and clear-finished.
- Library: filters (All / In game / Updates), inline game-folder banner,
  per-row menu, refresh action, backups/restore dialog, confirmations for
  destructive actions.
- Settings: Downloads, App updates, Game folder, Tools and storage, and
  About / Privacy / Licenses pages.
- Vexium is closed source: LICENSE is now a proprietary license, and the
  README, NOTICE and in-app Licenses text were updated to match.

### Addon install, speed and updates

- Game folder install fixed: picking the game root, the `garrysmod` folder or
  its `addons` folder now links correctly, and `garrysmod/addons` is created
  when it is missing. After a download finishes, the `.gma` copy is verified
  (size and final name) before it is recorded as installed.
- Install problems are no longer silent: a failed copy shows a "Not copied to
  game" note on the library row with the reason and a Copy to game / Choose
  game folder action, and a notification when a download finishes unlinked.
- Addon file index check no longer rejects addons that use backslash path
  separators; path traversal, absolute paths and drive letters are still
  refused.
- Faster downloads: up to 8 chunk workers scaled to addon size, keep-alive
  connection reuse, a single fsync per file, last-good CDN host and Steam CM
  route reuse, parallel HTTP range segments for large direct downloads, and
  smaller copies when decoding compressed chunks.
- Faster loading: Browse page 1 starts before background work, the next page
  is prefetched earlier, more preview slots and a larger decoded-image cache,
  sampled bitmap decoding straight from disk, and item detail opens with the
  preview and title it already knows while the full lookup runs.
- In-app updates: the default update feed points at the public Vexium release
  repo, so update checks work out of the box with no token. A different feed
  URL and an optional read-only token (for a private GitHub repository) can be
  set in Settings. The app downloads the APK, verifies that it has the same
  package name and signing key as the installed app, then opens the system
  installer. No token or account credential is built into the APK.
- Automatic update checks are on by default and can be turned off in Settings.
  Releases whose notes include `[force-update]` are shown as a required update
  that cannot be postponed, and are still offered when automatic checks are
  off.
- First launch asks for the game folder once, with a Choose folder button and
  a Skip button. Skipping keeps the setting available in Settings.
- Downloads: a pause / resume button sits directly on the downloads pill, so
  the active queue can be paused in one tap; paused downloads can also be
  removed from the downloads sheet.
- Fixed a pause/resume race where a stale download run could show "Paused"
  while bytes were still arriving, or pause a freshly resumed run. Only the
  newest attempt can now update progress or pause the task.
- The built-in update feed points at the public Vexium release repository, so
  update checks work without any setup. A different feed and an optional
  read-only token can still be set in Settings.

### Browse and discovery

- Keyless Workshop browsing by reading Steam's public Workshop page data:
  addons, collections, guides and videos; tag include/exclude filters; 7/30/90
  day trend window.
- Debounced live search plus explicit submit; pasted IDs and links resolve
  straight to the item or collection.
- Handles Steam's silent section/sort fallback, HTTP 429 and soft rate-limit
  pages with a clear "Steam is limiting requests" message and backoff.

### Downloads and library

- Anonymous Steam CM session over **WebSocket** (upstream-aligned logon) for
  depot manifest requests and depot keys, replacing the older TCP path that
  failed with EResult 20.
- Resumable depot downloads: manifest and chunk fetch from Valve CDN, chunk
  decryption, Zstandard/LZMA/zip unpacking, SHA-1 verification, parallel
  writes, pause/cancel, and atomic destination replace.
- Legacy direct-URL downloads keep HTTPS range resume.
- Library update checks, optional game-folder link through the Storage Access
  Framework (lists installed addons, copies finished `.gma` files into
  `garrysmod/addons`), backups with restore, and a local compatibility summary
  that never claims verified compatibility.
- Fixed: data-loss risk when replacing an existing addon file; pause/retry
  races; truncated GMA files now report a format error; library update flags
  clear when an item becomes unavailable; atomic JSON writes for queue,
  library and backups.

### Performance and bandwidth

- Preview images are no longer fetched unboundedly: a process-wide gate limits
  concurrent downloads to 4, coalesces duplicate in-flight requests, and
  cancels socket reads for cards that scroll away. Decoded bitmaps are cached
  by URL and target size so thumbnails and full-width heroes do not share a
  blurry or oversized entry.
- Every fetched Browse page is stored in the on-disk page cache (12 entries /
  4 MB / 24 h), so scrolling back or reopening paints from disk immediately
  and revalidates in the background.
- Auto-loading the next page is edge-triggered with a short settle delay and
  loads one page per scroll instead of chaining page fetches; a failed page
  does not auto-retry.
- Compose stability: `MainViewModel` is annotated stable; download progress
  ticks no longer recompose Browse (the task list is projected to a boolean
  pill state and collected only inside the pill host); filter chips are
  remembered.
- Freshness and manual refresh on Browse: "Showing saved results · updating…"
  / "Updated Nm ago" label plus a throttled refresh button that bypasses the
  in-memory page cache.
- Unsolicited background checks (library auto-check, automatic app-update
  check) only run on unmetered networks; manual actions always run immediately.
  Library auto-check is deferred off the first frame when entering the tab.

### Security and privacy

- HTTPS-only HTTP client with a host allow-list and per-hop redirect checks;
  cleartext traffic disabled in the manifest and network security config.
- Gzip support for Steam API and Workshop HTML; response size caps enforced on
  the inflated body.
- Update checker pinned to GitHub hosts only, accepts only `.apk` release
  assets; when a newer release is found, the APK is downloaded, checked for
  the same package name and signing key, then handed to the system installer.
  HTTP 404 from the feed is reported as no releases instead of an error.
- Download task file names validated on load; single-flight request throttling
  and short-lived page cache for `steamcommunity.com`.
- No account, API key, telemetry, analytics or device identifiers; Android
  backup disabled; privacy text updated to match actual behavior.

### Known limitations in 0.2.0

- Only Garry's Mod (appId 4000) is supported.
- In-app update checks use the built-in public release feed; a custom feed URL
  (and, for a private GitHub repo, a read-only access token) can be set in
  Settings, or the build can use `-Pmodshelf.updateApi=<url>`.
- The release build type has no signing configuration in the project; a
  signed APK must be produced with a local keystore before distribution.
- Compatibility results are static estimates from the addon file index and
  device profile; addon code is never executed.
