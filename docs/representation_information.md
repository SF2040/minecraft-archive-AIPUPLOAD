# Representation Information - Minecraft Java Edition world captures

Format: Minecraft Java Edition world folder, stored zipped. Captured on the client with a
Fabric mod: Archive World Downloader (AIP format 2) or WorldTools (AIP format 1). It contains
**only what the client was sent** (chunks near where the bot travelled), not the server's full world.

| Path in the zip | Format |
|---|---|
| `level.dat` | gzip-compressed NBT: world settings and version |
| `region/r.X.Z.mca`, `entities/r.X.Z.mca` | Anvil region files (blocks / entities), one file per 32x32 chunks |
| `playerdata/<uuid>.dat` | gzip-compressed NBT, one per player captured (only in AIPs from before v1.2) |
| `stats/<uuid>.json` | JSON player statistics (only in AIPs from before v1.2) |
| `data/` | NBT data files (maps, etc.) |
| `session.lock` | lock file written by Minecraft, no archival value |
| `WorldTools/Capture Metadata.md` | WorldTools' own description of the capture (format 1) |
| `wdl/download.jsonl`, `wdl/download.md` | Archive World Downloader's own record of the capture, for programs and for people (format 2) |

From Minecraft 26.1, worlds keep the region files under `dimensions/minecraft/<dimension>/`.

How to open: unzip into `.minecraft/saves/` and load with Minecraft Java Edition (the version in
`pdi/provenance.json`, or newer - Minecraft upgrades old worlds). To inspect without playing use an
NBT/Anvil tool such as NBTExplorer or Amulet Map Editor.

Software that produced the capture (exact versions are recorded per AIP in `pdi/provenance.json`):
Minecraft Java, Fabric Loader, Meteor Client (build detection), Baritone (pathing), and
Archive World Downloader with ViaProxy (format 2) or WorldTools with ViaFabricPlus (format 1) for the capture
and version compatibility. In format 2, the mod's files and the log name the server as `127.0.0.1:25568`,
because Minecraft joins through ViaProxy on the same PC. The real address is in `pdi/reference.json`.
