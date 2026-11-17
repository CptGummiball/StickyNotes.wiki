# Supported Versions

Sticky Notes 1.0.0 has one file per loader and Minecraft version. Each file was started and tested on exactly the
version it names; there is no file that claims an open range.

**Required on every version:** on Fabric the Fabric API.

## Which file do I need?

| Minecraft | Fabric | NeoForge |
|---|---|---|
| 1.21.1 | `stickynotes-1.0.0+mc1.21.1-fabric.jar` | `stickynotes-1.0.0+mc1.21.1-neoforge.jar` |
| 1.21.11 | `stickynotes-1.0.0+mc1.21.11-fabric.jar` | `stickynotes-1.0.0+mc1.21.11-neoforge.jar` |
| 26.3 | `stickynotes-1.0.0+mc26.3-fabric.jar` | `stickynotes-1.0.0+mc26.3-neoforge.jar` |

Checksums of all files: `SHA256SUMS` next to the files of each release.

## What "tested" means

For every version above, the exact file from the table (same checksum)

* started a dedicated server and a client,
* ran all automated game tests of the mod (placing on all six faces, limits and overlap, owner and lock rules,
  revision conflicts, text limits, removing and re-placing, notes dropping when their block breaks, is covered or
  a door opens, saving, crafting and dyeing, request limits).

In addition, a development build of the same code placed and wrote a note through the real client, the note editor
and the network on every version and loader, and on 26.3 a full client test with real keyboard and mouse input
covered unloading and reloading chunks, the Nether, 800 notes, reloading the world and a dedicated server.

Manual play tests are listed separately in the release notes; not every combination was played by hand.

## Exact versions used in testing

| Minecraft | Fabric Loader | Fabric API | NeoForge |
|---|---|---|---|
| 1.21.1 | 0.19.5 | 0.116.17+1.21.1 | 21.1.252 |
| 1.21.11 | 0.19.5 | 0.141.6+1.21.11 | 21.11.45 |
| 26.3 | 0.19.5 | 0.165.2+26.3 | 26.3.0.100 |

## Integrations

Sticky Notes has no integrations with other mods in 1.0 and needs none.
