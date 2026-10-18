# Verification and Security Model

Defixus checks client-reported resources against server policy. These checks help a community keep consistent client setups; they do not establish that a hostile client reports honestly.

## Join verification flow

1. **Minecraft configuration phase:** capable clients receive the current Mustlist manifest. Required loaded mods and active packs must match before entering the world. Missing resources can be prepared with consent; changed mods require closing Minecraft, applying them and restarting manually.
2. **Ordinary play-phase verification:** after joining, the server requests the mod/pack report. The client reports its loader's registered mods, including nested/launcher-managed entries, and selected resource packs. Release, protocol 2, loader family and Minecraft target are checked before accepting the report.
3. **Release check:** the reported Defixus release string must exactly equal the server release, including for ordinary staff/permission bypasses.
4. **Bypasses and integrity:** the server applies ordinary bypasses, then the Defixus presence/integrity check and resource policy for sections not bypassed.
5. **Decision:** approved reports succeed; unknown content warns or rejects according to settings. Applicable Denylist decisions and Checklist mismatches reject. Statistics and configured Discord events record the relevant play-phase outcomes.

The ordinary request is scheduled about one second after join and times out about 30 seconds after that request. A Java client unable to receive the ordinary report request is rejected. Mustlist preparation has its own configuration-phase protocol and inactivity timeout; it is not the same request.

Recognized Geyser Bedrock connections are exempt from the Java flows. Floodgate recognition alone is not the bypass condition.

## Policy precedence

### Mods

The reported Defixus release is checked before ordinary bypasses. The exact Owner and Moderator permission sets, or both join-bypass nodes, can skip ordinary verification after that release check. A single node skips only its corresponding section.

For a mod section that is checked:

1. Defixus itself uses its special presence/canonical-fingerprint logic.
2. An exact matching Mustlist artifact is accepted.
3. Ordinary content uses **Denylist → Allowlist/library bypass → Checklist → unknown-content policy**.

Allowlist and library approval accept identifiers without enforcing file bytes. Consequently, an Allowlisted ID with a conflicting Checklist reference is still accepted by the ordinary policy. Built-in Allowlist entries are always merged into the effective list.

A Checklist reference does not require presence. When an unbypassed resource reaches the Checklist check, a matching hash approves it and a mismatch rejects it. Unknown mods warn by default, or reject with `kick-unapproved-mods: true`.

### Resource packs

After Mustlist has established required resources, ordinary pack verification applies system/mod-provided pack exceptions first. These include recognized vanilla/Fabric packs, accepted raw system prefixes, pack names matching mod Allowlist IDs and names covered by approved mod IDs. Warning-only unknown mods can also contribute to this pack coverage.

An exact matching Mustlist pack is accepted. Remaining packs use **Denylist → Allowlist → Checklist → unknown-content policy**.

A Denylist entry therefore takes priority over ordinary Allowlist/Checklist approval, but does not override the earlier system/mod-provided pack exceptions or staff bypasses. Mustlist references that conflict with the Denylist are rejected when the catalog loads.

Unknown packs warn by default; `kick-unapproved-packs` rejects unknown packs at join and on activation. It does not reject an unknown pack merely because it was removed.

## Required resources and reload

Mustlist is a minimum mandatory set, not an exact whole-client inventory. It requires reported hashes for loaded mods and active packs before world entry, including for Java staff. Additional resources remain subject to ordinary rules.

Changing the catalog revision and successfully reloading requests fresh inventories from online Java players. Nonconforming clients are disconnected; missing replies expire after 30 seconds. These online checks do not download/install replacements automatically. Removing a requirement stops enforcing it without uninstalling local files.

Ordinary list edits alone do not trigger a full online inventory recheck. A failed replacement load preserves the previous effective policy. See [Mustlist configuration](Server-Configuration.md#mustlist) and [player preparation](Installation.md#required-server-resources).

## Resource-pack changes

The client reports added/removed selected packs when its normal pack-selection screen closes. This is event-driven reporting, not continuous monitoring of every local file or runtime mod change.

On the server:

1. Required-pack changes are checked against Mustlist first.
2. Exact Owner or `defixus:verification.bypass.pack.on_change` skips remaining ordinary change verification.
3. With `block-pack-change: true`, remaining reported changes are logged, optionally sent to Discord and ignored by ordinary pack policy.
4. Otherwise, added and removed entries are evaluated under ordinary pack rules. Unknown additions follow the kick switch; removal alone does not trigger that switch. Applicable denied entries or hash mismatches can reject either kind of reported change.

The server sends a screen-block exemption to exact Owner, exact Moderator and explicit pack-change bypass users. Moderator alone does not grant the server-side ordinary change bypass. This block is an aid for the normal client interface; the server does not independently restore a prohibited selection.

## Hashes and versions

| Resource | Fingerprint |
|---|---|
| Ordinary mod JAR or pack ZIP | SHA-256 of raw file bytes |
| Directory pack | SHA-256 over files in normalized relative-path order, including each relative path followed by its contents |
| Defixus JAR | Redacted |

Archive repacking can change a raw JAR/ZIP fingerprint even if visible content appears unchanged. A required directory pack has a separate transport ZIP hash and directory-content hash.

For Defixus, a same-Minecraft fingerprint mismatch is rejected. If Minecraft versions differ, the reported client fingerprint can instead match the hard-coded trusted entry for that client target; the Defixus release version must still match though. If no usable server fingerprint can be calculated, the server logs that condition and skips its hash comparison.

> Minecraft protocol translation remains external; I suggest ViaVersion/ViaFabric/ViaBackwards. Fabric/Quilt and NeoForge connections cannot cross.

## Multiplayer preview

The colored server-list indicator compares cached local information with the server's published ordinary policy. Green means no issue was found in that comparison; yellow indicates unknown content that can warn; red indicates an apparent rejection; gray means the detailed policy is unavailable.

The ping includes Mustlist counts and revision, not its full required-resource manifest. The indicator does not fully evaluate Mustlist or model the player's bypass permissions. Use **↓** or normal Join for preparation. Changed rules, cached inventories and actual permission checks can make the join result differ from the preview.

## Limits of this security layer

- A modified client can falsify mod IDs, versions, hashes, Minecraft version and pack reports. Hash comparisons are not remote attestation.
- Registered nested mods remain in the verification inventory. Their fingerprint uses the inner JAR's bytes through its parent container. Unknown or inaccessible origins report `UNAVAILABLE`; unexpected hashing failures can still report an error marker. Neither marker independently approves a resource.
- Allowlist/library approval intentionally does not verify an exact build. Use Mustlist for mandatory exact artifacts and non-overlapping Checklist entries for optional exact artifacts.
- Mod downloads inspect downloadable registered origins; they do not collect the player's entire Minecraft profile.
- Defixus does not analyze movement, combat or arbitrary mod behavior. Use suitable server-side gameplay checks alongside resource policy.

See [permissions](Permissions.md) for bypass details and [configuration](Server-Configuration.md) for defaults, migration and published data.
