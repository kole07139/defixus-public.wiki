# Commands and Statistics

Defixus registers `/defixus` for server owners (`LevelBasedPermissionSet.OWNER`).

| Command | Purpose |
|---|---|
| `/defixus list mods` | Displays effective mod whitelist, graylist, blacklist, and relevant settings. |
| `/defixus list packs` | Displays effective pack whitelist, graylist, blacklist, and relevant settings. |
| `/defixus scan mods` | Clears hash caches and reloads verification lists. |
| `/defixus scan packs` | Reloads verification data asynchronously. |
| `/defixus reload` | Reloads verification configuration/lists and hash caches; joins are temporarily blocked while reloading. |
| `/defixus stats` | Prints global statistics. |
| `/defixus player <name>` | Prints stored statistics for an online or previously seen player. |
| `/defixus cleanup` | Removes player-statistics files whose last-seen time is more than 90 days old. |
| `/defixus hash <modId>` | Prints a mod fingerprint. Use `defixus` to calculate the canonical Defixus fingerprint. |

Statistics are stored as JSON in `config/Defixus-anticheat/statistics/`: `global.json` and one `<uuid>.json` file per player. Player files can include names, UUID, join/session times, violation/kick history, and recently observed mod IDs. Back up the directory before manual edits; do not share these files publicly without removing personal data.

`/defixus reload` reloads verification data but not Discord event or console-webhook configuration. Restart for those integrations. A configuration reload does not change the running JAR's Minecraft target or dependency versions.
