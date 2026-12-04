# Arsenal: Evolved — server downloads

Public distribution repo for **Arsenal: Evolved** on **Paper 1.21.11**.

This repo holds only release artifacts and a small updater. The plugin source
lives in [Snipernode/ARSENAL-EVOLVED](https://github.com/Snipernode/ARSENAL-EVOLVED).
The resource pack stays a **separate artifact** — it is never embedded in the
plugin jar.

## Current release

This release adds the authored slash, impact and pulse models to the six weapon
sets with dedicated VFX: Inferno Cleaver, Chainbreaker, Soul Harvester, Titan
Gauntlet, Solar Codex and Aegis Core. It also wires in the new Astral Scepter and
projectile models, the Astral mark/barrage/impact phases, and the Chainbreaker
mark. Astral Barrage now uses the authored cast, bolt and impact displays while
keeping its homing behaviour and sounds. The Chainbreaker sigil stays above a
marked target until the mark expires, moves to a new target, or Chain Snare
consumes it. The pack now contains 37 authored item models; `particles.density: 0`
still suppresses both particle shapes and model displays, including the
persistent Chainbreaker sigil. The earlier casting-pace, weapon-presentation,
Voidlance spear, Solar Codex open/closed state, Chainbreaker projectile and Rift
Pierce direction fixes remain in place.

## What is here

| File | Purpose |
| --- | --- |
| `ArsenalEvolved-0.1.0-SNAPSHOT.jar` | Plugin jar; drop into the server `plugins/` folder. |
| `Headshot-Labs-ResourcePack.zip` | Headshot Labs companion resource pack for Minecraft 1.21.11 (format 75, carrying the Arsenal: Evolved weapon models). |
| `Headshot-Labs-ResourcePack.zip.sha1` | Pack hash used by the plugin's pack delivery/hosting. |
| `manifest.json` | Current version, file sizes and SHA-1/SHA-256 hashes. |
| `update.sh` | Checks the manifest and downloads only files that changed. |

## First install

From the server directory:

```bash
mkdir -p plugins/ArsenalEvolved/resourcepack
curl -fsSLo plugins/ArsenalEvolved-0.1.0-SNAPSHOT.jar \
  https://raw.githubusercontent.com/Snipernode/aresnal-evolved-resource-pack-repo/main/ArsenalEvolved-0.1.0-SNAPSHOT.jar
curl -fsSLo plugins/ArsenalEvolved/resourcepack/Headshot-Labs-ResourcePack.zip \
  https://raw.githubusercontent.com/Snipernode/aresnal-evolved-resource-pack-repo/main/Headshot-Labs-ResourcePack.zip
curl -fsSLo plugins/ArsenalEvolved/resourcepack/Headshot-Labs-ResourcePack.zip.sha1 \
  https://raw.githubusercontent.com/Snipernode/aresnal-evolved-resource-pack-repo/main/Headshot-Labs-ResourcePack.zip.sha1
```

Then start the server once to generate `plugins/ArsenalEvolved/config.yml`.

## Updating

Run the updater from the server root (the directory that contains `plugins/`):

```bash
curl -fsSL https://raw.githubusercontent.com/Snipernode/aresnal-evolved-resource-pack-repo/main/update.sh -o update-arsenal.sh
chmod +x update-arsenal.sh
./update-arsenal.sh
```

It prints `UP-TO-DATE`, `UPDATE AVAILABLE`, or `INSTALLED` for each file and
verifies SHA-256 before replacing anything. To only check for updates without
changing files:

```bash
./update-arsenal.sh --check
```

Override destinations if your server uses a non-standard layout:

```bash
PLUGIN_DIR=/srv/minecraft/plugins \
PACK_DIR=/srv/minecraft/plugins/ArsenalEvolved/resourcepack \
./update-arsenal.sh
```

After an update, restart the server, or run `/arsenal reload` and
`/arsenal pack reload` in-game. Players will be sent the new pack when it is
enabled for auto-send, or on demand with `/arsenal pack send <player>`.

## Manifest

`manifest.json` is the source of truth for the updater:

```json
{
  "minecraft": "1.21.11",
  "source_commit": "<source commit>",
  "artifacts": {
    "plugin": { "file": "...", "version": "...", "size": 0, "sha1": "...", "sha256": "..." },
    "resourcepack": { "file": "...", "version": "...", "size": 0, "sha1": "...", "sha256": "..." }
  }
}
```

Every artifact update should refresh the file, its `.sha1` sidecar (pack only)
and the manifest in the **same commit**, so a server can never fetch a mismatched
pair.

## Publishing

Updates are published from the source repo with `./scripts/publish-dist.sh`.
It rebuilds both artifacts, refreshes `manifest.json`, commits and pushes in a
single step. Servers then run `update.sh` (or `update.sh --check`) to pick up the
new files.
