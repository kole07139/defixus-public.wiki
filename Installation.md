# Installation

## Choose the correct build

| Artifact target | Minecraft versions | Java |
|---|---|---|
| 1.21.11 | 1.21.11 | 21+ |
| 26.1.x | 26.1, 26.1.1, 26.1.2 | 25+ |
| 26.2 | 26.2 | 25+ |
| 26.3 | 26.3 | 25+ |

Fabric and Quilt use the same `defixus-fabric-quilt` JAR and require compatible Fabric API. NeoForge uses its own `defixus-neoforge` JAR and needs no Fabric API. Install dependencies for the actual game version, especially within 26.1.x. Mod Menu and Cloth Config are optional client enhancements.

### Connections and older builds

Server and clients need the same release and protocol 2. Older builds must be replaced even if their release string is also 1.1.0-beta.1. Cross-version connections additionally require an external Minecraft protocol translator. Fabric/Quilt and NeoForge connections cannot cross families (by hard-code, but if someone makes the two big loaders compatible, I will unlock this). For the cross-version player, I suggest ViaVersion ViaFabric, with ViaBackwarks too.

## Server

1. Install Fabric, Quilt or NeoForge for the intended Minecraft version and accept Minecraft's EULA.
2. Put the correct Defixus JAR, plus compatible Fabric API for Fabric/Quilt, in the server's `mods/` folder.
3. Start the server and review `config/Defixus-anticheat/`.
4. Set up [verification rules and required resources](Server-Configuration.md).
5. Run `/defixus reload` after verification changes. Restart after editing Discord configuration files.

Mod Menu and Cloth Config are unnecessary on a dedicated server with the current build. Back up configuration before upgrades.

## Client

Install the correct Minecraft/loader profile and matching Defixus artifact. Fabric/Quilt also need compatible Fabric API. Add any required mods, or follow the preparation flow below.

Use `/defixusclient` in game for Defixus language settings. With Mod Menu installed, its Defixus settings entry uses Cloth Config when available and a native screen otherwise. Cloth Config alone does not add a separate settings entry. These settings change Defixus messages, not Minecraft's interface language.

## Required server resources

Mustlist defines the server's minimum set of exact loaded mods and active packs. It does not require an identical complete modpack.

1. Connect normally with **Join**, or click **↓** beside the server's multiplayer indicators to prepare without entering the world.
2. If resources need preparation, review the server's files and approve **Download and prepare**. Only approve mod code from servers you trust.
3. Matching local files are reused. Required packs are selected for the connection.
4. If mods need changing, choose **Close Minecraft and apply**. The local helper waits for Minecraft to exit, verifies the approved files again, backs up replacements and applies the transaction.
5. Restart Minecraft manually using the **same launcher profile**, then reconnect.

The matching Defixus release and loader dependencies must already be installed. No Discord application or extra server account is involved in resource preparation.

The client remembers an accepted revision for the server address. Locally matching resources can be reused on later connections; a new revision or missing/changed local resources needs review again. The previous pack selection is restored on leaving, including preparation-only connections. Downloaded files remain in the profile.

### When manual work is needed

Automatic replacement supports ordinary mod JARs directly in that profile's `mods/` folder. Installed launcher-managed or nested mods require an update through the launcher or containing mod. The helper does not change launcher settings or relaunch Minecraft.

Downloaded native metadata, bundled dependencies and dependency constraints are prechecked. The active loader remains authoritative at the next launch; unusual launchers or dependency overrides can require manual intervention.

Pack-only preparation can apply while Minecraft remains open. If a pack ZIP is locked, the flow can require closing Minecraft instead. Do not modify approved files before application: changed fingerprints abort replacement. See [preparation files and recovery](Server-Configuration.md#preparation-files-and-recovery) for backups and installer results.

A Mustlist update may disconnect online players whose reported resources no longer match. Reconnect to prepare the new set. Staff bypasses do not exempt Java players from Mustlist.

## Geyser and Floodgate

Bedrock exemption depends on **Geyser's API identifying the connection as Bedrock**. Floodgate provides additional identity recognition when present; Floodgate alone is not the condition that grants this exemption. Recognized Geyser Bedrock connections skip the Java Mustlist and ordinary client-report verification flows.

## First-use checks

- Confirm the server and Java clients use matching Defixus release strings and suitable Minecraft artifacts.
- Confirm your loader resolves the required dependencies.
- Test ordinary unknown-content warnings before enabling `kick-unapproved-mods` or `kick-unapproved-packs`.
- Review built-in Allowlist/library approval before expecting Checklist hashes to apply.
- Test Mustlist preparation and restart with a disposable client profile.
- Keep backups when changing versions or policies.
