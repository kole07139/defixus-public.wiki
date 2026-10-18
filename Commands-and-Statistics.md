# Commands and Statistics

The command source matters. List, reload, cleanup and hash require exact Owner permissions and can run in the server or Discord console. Scan, download, statistics and panel commands require an in-game player. See [Permissions](Permissions.md) for exact nodes and automatic access.

## Commands

| Command | Purpose |
|---|---|
| `/defixus list mods` | Effective mod Allowlist, Checklist, Denylist, Mustlist entries and relevant settings. |
| `/defixus list packs` | Equivalent resource-pack report. |
| `/defixus scan <player> mods` | Fresh downloadable mod inventory from an online compatible client. |
| `/defixus scan <player> packs` | Installed resource-pack ZIPs/directories, including inactive packs. |
| `/defixus download <player> mod <mod-id>` | Retrieve one standalone registered mod JAR. |
| `/defixus download <player> pack "Pack Name.zip"` | Retrieve one installed pack; quote names containing spaces. |
| `/defixus download <player> mods` | Retrieve the target's downloadable mod inventory. |
| `/defixus download <player> packs` | Retrieve installed resource packs. |
| `/defixus download <player> unapprovedmods` | Retrieve mod inventory entries failing the ordinary download approval filter. |
| `/defixus download <player> unapprovedpacks` | Equivalent pack filter. |
| `/defixus reload` | Replace verification settings, lists, Checklist hashes and Mustlist; temporarily block new joins. |
| `/defixus stats global` | Global counters. |
| `/defixus stats player <player>` | Stored report for an online or previously recorded player, found by name. |
| `/defixus cleanup` | Remove player-statistics files older than 90 days since last seen. |
| `/defixus hash <modId>` | Print the server-side mod fingerprint; `defixus` uses the canonical Defixus algorithm. |
| `/defixus panel` or `/dp` | Open the in-game verification/webhook settings panel. |
| `/defixus report <id> <page>` | Internal navigation for a cached report owned by the requester. |
| `/defixusclient` | Client command opening native Defixus language settings. |

## Inventory scans and downloads

Ordinary join verification reports registered and loaded mods, including nested mods, and **active** packs. Administrative scans use a different downloadable inventory: nested mods and the Java runtime entry are excluded, and pack scans inspect the client's `resourcepacks/` directory, including inactive ZIPs/directories.

Each scan row shows resource details on hover. A download action appears only when the viewer has the relevant download access. A scan does not grant download permission.

Files are stored under `config/Defixus-anticheat/downloads/<player-uuid>/`. Resource-pack directories are archived into ZIPs. These inspection downloads are not automatically installed and are separate from Mustlist's server → client preparation. They do not collect the entire Minecraft client/profile.

| Transfer behavior | Current value |
|---|---|
| Per-file maximum | 256 MiB |
| Scan response timeout | 30 seconds |
| File response timeout | 120 seconds |
| File-transfer chunks | 32 KiB |
| Bulk ordering | One requested file at a time |

The server validates response identity, chunk sequence/count, size and filenames, then records a SHA-256 for received bytes. That recorded digest is not a promise that a hostile client supplied truthful scan data or that the transfer was compared with an independently trusted artifact. Existing final download files receive a unique name instead of being overwritten.

The `unapproved*` download filter checks **Denylist → Allowlist → matching Checklist hash**. Mod Allowlist approval includes the configured library bypass. The filter does not consult Mustlist approval or all the system/mod-provided exceptions of join-time pack verification. A required artifact can therefore appear in this filtered download.

Bulk downloads show a blue boss bar with file percentage, transfer speed and successful/total file counts. Failure summaries list individual files and reasons. The local server console records the requested inventory and final transfer summary. Disconnects or revoked download access cancel affected work.

## Reports and client settings

In-game rule lists, scans, statistics and download summaries use **eight rows per page**. Navigation is private to the requesting UUID and rechecks the report permission. Reports expire after five minutes; the refresh action reruns the original command where offered. At most four cached reports per player and 64 globally are retained, so older pages can expire earlier through eviction.

Hover text contains available hashes/details, and authorized download actions remain clickable. Console reports print complete plain text instead of interactive pages for commands that accept console sources.

`/defixusclient` works without Mod Menu or Cloth Config. The client selects English, Italian, Spanish, German, French, Brazilian Portuguese or Russian. The preference affects Defixus messages, not Minecraft's own language.

## Settings panel

The panel saves these verification switches:

- `library-bypass`
- `block-pack-change`
- `kick-unapproved-mods`
- `kick-unapproved-packs`

Discord pages provide a master event-webhook switch, rich-format switch, event switches and separate command-dispatch/tracking switches. Green/red wool indicates enabled/disabled settings. A failed save is reported and the toggle is reverted.

**All Discord webhooks** is the master for event notifications. It does not control the personal console bot or the one-way console webhook. Rich format changes presentation and extra fields, not event enablement.

Command alerts require the event master, command event switch, command-tracking switch and a matching command entry. Webhook URLs and command names are edited in `discord/webhook.json`, not in the panel.

Verification panel changes affect subsequent checks; pack-screen settings are broadcast immediately. A normal rules reload does not recheck every online ordinary inventory. A changed Mustlist revision does trigger online rechecks.

`/defixus reload` does not reload Discord files, credentials, dependency versions or the running JAR. Restart after editing Discord configuration. See [configuration](Server-Configuration.md) and [Discord Integration](Discord-Integration.md).

## Statistics

Files are stored in `config/Defixus-anticheat/statistics/`: `global.json` and `players/<uuid>.json`.

Global data includes checked reports, successful verifications, total/categorized kicks, detection counters, disconnects, staff join bypasses and server starts/stops. “Players checked” is a counter of reports passing the release check, not a count of unique players. Warning-only unknown content also contributes to detection counters; a detection count is not necessarily a kick.

Player data includes name, UUID, timestamps, connections, successful joins, kicks, categorized detections, last observed mod IDs, staff bypass use and session totals. Session play time and average duration are stored when a verified session ends; the chat report does not display every persisted field.

Up to ten recent violation records are stored and up to five are displayed. Categories retain historical JSON names for compatibility. Some failures, such as mixed violations or AC-701, increase total kicks without a matching legacy category counter.

Configuration-phase cancellations/rejections occur before the ordinary player session and are not all recorded as verification kicks. Play-phase required-resource failures use AC-701 through the verification kick path.

Startup cleanup and `/defixus cleanup` inspect current and legacy player-statistics locations and attempt removal of records older than 90 days. Readers are closed before deletion, including on Windows; unreadable records and files locked by another process are retained, and only successful deletions are counted. Back up records before manual changes; keep player data and inspection files within the intended staff audience.
