# Vexium Privacy Policy

_Last updated: 2026-12-18 · Applies to Vexium 0.2.0 (Android, `com.boo271.modshelf`)_

Vexium has no account, no ads, no analytics, and no tracking. It does not read
other apps. It does not collect or transmit any personal information to the
developer.

## What Vexium stores on your device

- Your download queue, library records, backups, settings and cached Workshop
  pages/previews are stored only on this device, in the app's private storage.
- Android backup is disabled (`allowBackup=false`), so this data is not copied
  to Google's servers or transferred to another device by the system.
- Downloaded addons stay in the app's storage until you share or remove them.
- No Steam password, Steam Guard code, or personal Steam profile is ever
  requested, entered, or stored. Vexium does not ask you to sign in.

## What Vexium connects to

Vexium only makes network requests you trigger or enable:

| Destination | Purpose | When |
|---|---|---|
| `steamcommunity.com` | Browse/search Workshop listings; read public Workshop item pages | When you browse, search, filter or open an item/collection |
| `api.steampowered.com` | Public Workshop item and collection metadata | When you open an item/collection, check the library for updates, or queue a download |
| Steam content servers (Valve CM servers, raw TCP; Steam content CDN over HTTPS) | Anonymous session used to fetch depot manifests and download Workshop addon content | When you download an addon |
| `images.steamusercontent.com` (Steam image CDN) | Preview images shown in Browse, detail and library | When previews are displayed |
| `api.github.com` / GitHub release hosts | Check for a newer Vexium release and download its APK | Once a day in the background (for updates and critical fixes), or when you tap "Check now". |

All HTTP traffic uses HTTPS and is restricted to an allow-list of hosts; the
app refuses cleartext HTTP and re-checks every redirect. The anonymous Steam
session uses no username, password, API key, or device identifier.

## Permissions

- **Internet / network state** — load Workshop pages, previews, metadata and
  downloads; detect Wi-Fi vs. mobile data for the "Wi-Fi only" and automatic
  background-check options.
- **Notifications** — show download progress and completion. Requested the
  first time you start a download, never on launch. Denying it does not block
  downloads; progress remains visible in the app.
- **Foreground service (data sync)** — keep a download running while you use
  other apps or the screen is off.
- **Install unknown apps** — only used to hand a downloaded Vexium update to
  Android's package installer. Android asks you to allow it the first time.

## Game folder access

If you choose a game folder, Vexium only reads that folder's addons directory
to list installed addons and copies new downloads into it. Access is granted
through Android's Storage Access Framework and scoped to the folder you pick.
Nothing outside that folder is read or changed, and you can unlink it at any
time in Settings.

## App updates

Vexium checks for updates in the background at most once a day, or when you
tap "Check now". Automatic checks are on by default and can be turned off in
Settings; even when they are off, Vexium still checks quietly for critical
fixes, which may be required before the app can continue. Normal releases are
only offered while automatic checks are on or when you check manually. The
default release feed points at Vexium's public GitHub releases; an optional
custom feed URL and read-only access token (for a private or different GitHub
repository) can be set in Settings and are stored only on this device. The
token is only sent to GitHub over HTTPS for update checks and downloads. When
a newer release is found, Vexium downloads the APK, checks that it is signed
with the same key as the installed app, and hands it to Android's installer.
The install always needs your confirmation.

## Children and data sharing

Vexium does not knowingly collect data from anyone, including children. It
does not sell, share, or transfer data to third parties. Requests go directly
to the services listed above (Steam and, if enabled, GitHub), which receive
your IP address as any network request does.

## Changes and questions

This policy may be updated with future app versions; the current version is
always bundled in the app under **Settings → Privacy**. Questions can be
raised with boo271 on Discord.
