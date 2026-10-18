# Defixus Wiki

Defixus helps Minecraft SMP communities define client-resource rules, prepare required mods and packs, inspect online clients and keep administration visible. This documentation describes Defixus 1.1.0-beta.1 for Minecraft 1.21.11, 26.1.x, 26.2 and 26.3, with a shared Fabric/Quilt JAR and separate NeoForge JARs.

## Pages

- [Installation](Installation.md) — dependencies, player setup, required-resource preparation and restart.
- [Server Configuration](Server-Configuration.md) — Allowlist, Checklist, Denylist, Mustlist, defaults, migration and reload.
- [Permissions](Permissions.md) — command access, staff exemptions and precise bypass scope.
- [Verification and Security](Verification-and-Security.md) — decision order, hashes, multiplayer preview and limitations.
- [Discord Integration](Discord-Integration.md) — personal application setup, shared two-way console and independent event alerts.
- [Commands and Statistics](Commands-and-Statistics.md) — scans, downloads, paginated reports, panel and stored data.

## Important security limitation

Client IDs, versions, hashes and pack reports can be falsified by a modified client. Checklist and Mustlist compare reported fingerprints with trusted references; they do not prove runtime honesty. Allowlist intentionally approves identifiers without enforcing file bytes. Use Defixus alongside suitable server-side gameplay checks and read the [security model](Verification-and-Security.md). A runtime anti-cheat based on behaviour is also in development inside defixus.