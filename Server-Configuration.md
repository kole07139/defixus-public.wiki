# Server Configuration

This guide describes the current Minecraft 26.3 implementation. Paths are relative to `config/Defixus-anticheat/` unless stated otherwise.

## Files and directories

```text
Defixus-anticheat/
├── verification/
│   ├── settings.json
│   ├── mod_allowlist.json
│   ├── mod_denylist.json
│   ├── pack_allowlist.json
│   ├── pack_denylist.json
│   ├── checklist/
│   │   ├── mods/
│   │   └── packs/
│   ├── mustlist/
│   │   ├── mods/
│   │   └── packs/
│   ├── server-rank-tokens.json
│   └── migration-backup/
├── discord/webhook.json
├── console/
│   ├── discord-bot.json
│   └── discord-webhook.json
├── statistics/
│   ├── global.json
│   └── players/<uuid>.json
├── downloads/<player-uuid>/
└── required-cache/
```

Verification files are created when a server initializes. Download and migration directories appear when used. Client installations also use `client.json`, `client/server-rank-tokens.json`, `client/required-resources.json`, `required-staging/` and `required-backups/`.

## Verification settings

The default `verification/settings.json` is:

```json
{
  "config-version": 1,
  "language": "en_us",
  "library-bypass": true,
  "block-pack-change": true,
  "kick-unapproved-mods": false,
  "kick-unapproved-packs": false,
  "unapproved-mod-warning": "",
  "unapproved-pack-warning": ""
}
```

| Setting | Behavior |
|---|---|
| `config-version` | Schema version, currently 1. Leave it unchanged; legacy files without it migrate from version 0. |
| `language` | Default language for server messages and Discord event notifications. |
| `library-bypass` | Allows heuristically recognized library/dependency mod IDs during ordinary mod approval. |
| `block-pack-change` | Blocks normal client pack selection for players without an exemption. Ordinary reported changes are logged and ignored while enabled; Mustlist is checked first. |
| `kick-unapproved-mods` | Rejects unknown mods instead of warning. |
| `kick-unapproved-packs` | Rejects unknown packs at join and on activation. Removing an unknown pack does not trigger this switch. |
| `unapproved-mod-warning` | Optional sentence before the unapproved mod names. Blank uses localized built-in text. |
| `unapproved-pack-warning` | Equivalent override for resource packs. |

Unknown-content switches do not control applicable Denylist decisions or Checklist hash mismatches: those already reject resources. Ordinary bypasses and pack exceptions still apply.

Supported message languages are `en_us`, `it_it`, `es_es`, `de_de`, `fr_fr`, `pt_br` and `ru_ru`. Each client can choose a separate language through `/defixusclient` or Mod Menu; the choice is saved in `client.json`. Mod Menu and Cloth Config are optional in this build. Nonblank warning overrides are shown verbatim in every language. Missing translations fall back to English.

## Allowlist, Checklist and Denylist

| Rule | Files beneath `verification/` | Purpose |
|---|---|---|
| Allowlist | `mod_allowlist.json`, `pack_allowlist.json` | Accept an identifier without checking its file hash. |
| Checklist | `checklist/mods/`, `checklist/packs/` | Compare a reported resource with the reference hash when the resource reaches that check. Its presence is optional. |
| Denylist | `mod_denylist.json`, `pack_denylist.json` | Reject an identifier during ordinary list checks. |

List files contain JSON arrays. For example, a pack Allowlist can contain:

```json
[
  "my-community-pack",
  "event-pack*"
]
```

Mod IDs are trimmed and lowercased; mod rules match exact IDs. Pack rules normalize names and may end in `*` for a prefix match. Normalization removes paths, a `file/` or `file:` prefix, supported archive extensions, formatting codes, diacritics and non-alphanumeric characters, then lowercases the result. For example, `file/Éclair Pack.zip` becomes `eclairpack`.

Mod references use native Fabric, Quilt (JSON or JSON5) or NeoForge metadata. Missing or invalid metadata and duplicate IDs in one layer reject loading. Packs use ZIPs or directories. ZIP/JAR references compare file bytes; directory packs compare their contents and relative paths.

### Version-specific mod references

Both `verification/checklist/mods/` and `verification/mustlist/mods/` support this layout:

```text
mods/
  shared-mod.jar
  1.21.11/old-client-mod.jar
  26.1.x/patch-family-mod.jar
  26.2/current-mod.jar
  26.3/newest-mod.jar
```

Direct JARs are common defaults. The matching target folder overrides those defaults by mod ID, including provided aliases. One `26.1.x` folder covers 26.1, 26.1.1 and 26.1.2. References are chosen from the client's validated Minecraft version, so a 26.3 server can supply 1.21.11 references when an external Minecraft protocol translator permits that connection.

Duplicate IDs in the same layer are errors. Replacing a multi-mod JAR must cover all its IDs; partial replacement is rejected. Unrelated subdirectories are not scanned recursively. Allowlist, Denylist and pack folders remain shared. A failed reload of any target leaves the previously published policy active. `/defixus list mods` groups references by target; multiplayer badges use the local client's target.

For ordinary mod content, the order is **Denylist → Allowlist/library bypass → Checklist → unknown-content setting**. Defixus's own integrity check and exact Mustlist approval have separate handling. Packs have earlier system/mod-provided exceptions; see [the full policy order](Verification-and-Security.md#policy-precedence).

Built-in Allowlist IDs are always merged into the effective lists, even if removed from the JSON. The defaults include Defixus, core Fabric components and several common client mods such as Sodium and Iris. Library approval is heuristic, not an inspection of a mod's behavior. To require an exact artifact for an ID already approved this way, use Mustlist. Adding a Checklist file alone does not override Allowlist or library approval.

Use `/defixus list mods` and `/defixus list packs` to inspect effective entries and Mustlist resources.

## Mustlist

Mustlist is the minimum set of exact loaded mods and active packs required from every Java player, including staff. Extra resources still follow ordinary rules.

1. Put trusted client-compatible JARs for your loader in `verification/mustlist/mods/` or the matching target subfolder above.
2. Put pack ZIPs or directories directly in `verification/mustlist/packs/`.
3. Use lowercase `.jar` and `.zip` extensions for these files.
4. Run `/defixus reload`.

Required mods must contain valid native loader metadata with IDs and versions and must support clients. NeoForge multi-mod files and JarJar dependencies, and Quilt provided IDs and dependency alternatives are read during preparation. Cross-family required mods are rejected. Packs use the normalized filename/directory ID. Keep names consistent across clients and avoid names that normalize to the same ID.

The server snapshots resources in `required-cache/` and supplies a manifest over the Minecraft configuration connection, before world entry. Protocol 2 validates release, protocol, loader family and Minecraft target before sending that target's manifest. A recognized Geyser Bedrock player is exempt. Java clients must use the current protocol even when an old build has the same release string.

Invalid references, duplicate Mustlist IDs, a required-and-denied resource, unsafe filenames or oversized resources reject the new policy. A failed reload retains the previous active policy. Only supported direct entries are cataloged; unrelated extensions are ignored.

| Limit | Value |
|---|---|
| Required resources per catalog | 1,024 |
| Transport size per resource | 256 MiB |
| Expanded directory-pack contents | 256 MiB |
| Manifest JSON | 1 MiB |
| Resource transfer window | Up to eight 24 KiB chunks per connection |
| Online recheck response | 30 seconds |

Resources are fetched by catalog key from immutable snapshots. There are no external download URLs or arbitrary server-path requests.

Changing catalog contents or manifest metadata changes its revision. After a successful reload with a changed revision, online Java players receive fresh inventory requests. Missing/altered required mods or inactive/altered packs cause disconnection; unanswered requests expire. Online rechecks do not install replacements in the background: players reconnect to prepare them. Removing a requirement does not uninstall local files.

Reported pack changes are checked against Mustlist before ordinary bypasses and `block-pack-change`. Disabling or altering a required pack fails that check even for staff. See [player preparation](Installation.md#required-server-resources) for consent, activation and restart steps.

### Preparation files and recovery

Client downloads are staged under `required-staging/<session>/`. Replaced files are backed up beneath `required-backups/<session>/mods/` or `resourcepacks/`, outside Fabric's active mod directory.

The installation plan is `install.properties`. When the post-exit helper is used, `helper-ready` signals startup and `apply-approved` records final approval before Minecraft closes. `installer.log` captures helper output; `result.txt` contains `SUCCESS` or an `ERROR:` message after the helper finishes. Successful in-process pack installation also writes `SUCCESS`.

The installer checks staged fingerprints and the approved old files before replacement. It rejects unrelated existing targets and attempts to restore completed replacements if a later operation fails. File locks or filesystem failures can prevent full rollback; inspect the result and retained backups before retrying. Keep backups until the next launch is checked.

## Reload and panel changes

`/defixus reload` builds replacement verification settings, lists, Checklist hashes and a Mustlist snapshot before publishing them on the server thread. New joins are blocked while reload runs. Invalid JSON or unsupported settings schema versions are preserved and reject replacement loading.

A changed Mustlist revision triggers online inventory checks. Ordinary Allowlist/Denylist/Checklist edits alone do not recheck every connected player; they affect subsequent checks. Reload also clears hash caches and synchronizes pack-screen settings.

The in-game panel saves four verification switches and Discord event switches immediately when saving succeeds. It does not edit resource lists, webhook URLs, bot credentials or command-tracking entries. Changes to Discord configuration files require a server restart; verification reload does not reload them. See [commands](Commands-and-Statistics.md) and [Discord setup](Discord-Integration.md).

## Migration

>  ⚠️ **Do always an update with the next-new version!**

Back up the full configuration directory before upgrading.

This window will be updated for the next migration version:

| Legacy path (≤ 1.1.0-alpha.1) | Current path (≥ 1.1.0-beta.1) |
|---|---|
| `verification/config.json` | `verification/settings.json` |
| `verification/mod_whitelist.json` | `verification/mod_allowlist.json` |
| `verification/mod_blacklist.json` | `verification/mod_denylist.json` |
| `verification/pack_whitelist.json` | `verification/pack_allowlist.json` |
| `verification/pack_blacklist.json` | `verification/pack_denylist.json` |
| `verification/graymods/` | `verification/checklist/mods/` |
| `verification/graypacks/` | `verification/checklist/packs/` |
| `statistics.json` | `statistics/global.json` |
| `players/<uuid>.json` | `statistics/players/<uuid>.json` |

List/folder migration preserves originals under `verification/migration-backup/`. Conflicting destination bytes abort that migration instead of overwriting files. Legacy settings/statistics moves occur only when the current destination does not exist.

The old root `server-rank-tokens.json` is split: client address tokens go to `client/server-rank-tokens.json`, server player records to `verification/server-rank-tokens.json`; a root `migration-backup/` retains the original. These tokens personalize the role label on server-list pings and do not grant game permissions. Accepted Mustlist revisions use the separate `client/required-resources.json`.

Legacy event-webhook formats and command-name arrays are converted on startup. Existing permission identifiers, translation keys, ping field names and statistics JSON fields retain compatibility. Retired external Discord bridge files remain inactive; see [Discord migration](Discord-Integration.md#troubleshooting-and-older-configurations).

## Data and privacy

Server-list pings publish ordinary policy lists and Checklist fingerprints, settings, Mustlist counts/revision and optionally the role recognized from a rank token. Treat ordinary policy contents as public. Large policies omit the detailed lists from the ping.

Statistics and inspection downloads expose player identity and reported client content. Console forwarding can include chat, commands, file paths and exceptions emitted by other mods. Restrict access to server files and Discord destinations to the intended audience.
