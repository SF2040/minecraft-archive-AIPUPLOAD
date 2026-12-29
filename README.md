# Minecraft Auto-Archiver - archive repository

Archive of Minecraft Java Edition worlds captured from public servers by the Auto-Archiver
and organised after the OAIS reference model (ISO 14721:2025 / CCSDS 650.0-M-3).
This is a personal prototype; it follows OAIS as a framework, not as a certification.

## Designated Community
People who study or preserve Minecraft servers and player-built structures (archivists,
researchers, historians) and can open a Java Edition world.

## Virtual Submission Agreement
Accepted: world captures made through the Auto-Archiver, together with Minecraft's log and the
archiver's `archival_log.txt`. They come from Archive World Downloader (folder named
`<ip>_<port>_<date>T<time>`, AIP format 2) or, with older versions, from WorldTools (folder or zip named
`<ip>_<port>`, AIP format 1). The format is in `aip.json` under `schema`.
Each submission (SIP) is checked at ingest and gets a status in `catalogue.csv`:

| qa_status  | meaning |
|------------|---------|
| complete   | the capture mod reported the save, its metadata file is present, and nothing was reported as lost |
| incomplete | stored, but the save failed, was not confirmed or lost something (see `qa_checks` in `aip.json`) - use with care |
| unverified | files look fine but no Minecraft log evidence was available |
| rejected   | not stored (empty, corrupt, no level.dat / region data, or too large) |

## Layout
    aips/<ip>_<port>_<timestamp>/   one Archival Information Package per capture
        content/                    the world (zip)
        pdi/                        preservation description information (reference, provenance,
                                    context, fixity, access rights, log excerpt)
        aip.json                    packaging information: every file and its SHA-256
    catalogue.csv                   descriptive information: one row per AIP
    reports/                        ingest receipts and storage confirmations
    docs/representation_information.md   how to open the worlds

In `catalogue.csv`, `worldtools_saved` says whether the capture mod reported the save, for both mods.
Archive World Downloader does not count players, so `players` is 0 for its worlds.

Times without a time zone come from the archiving PC's local clock.

## Checking integrity
    python upload_aip.py --repo . --verify-only

## Access rights - read before sharing
Worlds were captured from public servers by joining as an ordinary client. The server owners and
players were not asked for permission and rights are unknown, so nothing here is cleared for reuse.
The archiver's own player files, player ID and Minecraft username are removed from new AIPs, but
worlds and log excerpts may still name other players. AIPs from before v1.2 may still contain the
archiver's own player files (`playerdata/` and `stats/`).

## Stack
(*) = required

- *Windows, Python 3.12, Java 21
- *PyAutoGUI (types the commands in Minecraft)
- *[ViaProxy](https://github.com/ViaVersion/ViaProxy) (joins servers on other Minecraft versions)
- *Minecraft Java Edition 1.21.4 with Fabric
- Mods:
  - *Fabric API
  - *[Meteor Client](https://meteorclient.com/) with [Trouser Streak](https://anticope.pages.dev/addons/?addon=etianl%2FTrouser-Streak) (BaseFinder module, finds builds)
  - *[Archive World Downloader](https://modrinth.com/mod/wdl) (downloads the world)
  - *[Baritone](https://meteorclient.com/api/downloadBaritone) (pathing)
  - [ImmediatelyFast](https://modrinth.com/mod/immediatelyfast), Lithium, Sodium and Sodium Extra (performance)
- Format 1 AIPs were captured with [WorldTools](https://www.curseforge.com/minecraft/mc-mods/worldtools) and
  [ViaFabricPlus](https://modrinth.com/mod/viafabricplus) instead of Archive World Downloader and ViaProxy.
- [Data source](https://github.com/kgurchiek): list of open servers (https://api.cornbread2100.com/)
