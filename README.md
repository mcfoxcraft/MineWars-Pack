# MineWars Pack (public distribution)

Public download mirror for the **Foxcraft Mine Wars resource pack**: icons, menus, music and signals. This repo holds **only
the built packs**, published as GitHub Releases so Minecraft clients can fetch them anonymously over GitHub's CDN.

The pack **source** (pictures, models, fonts, scores, build tooling) lives in the private `mcfoxcraft/MineWars` repo, next to
the game itself. Don't edit anything here by hand: releases are made from that source by `./release-pack.sh vX.Y.Z`.

## Current release

**[The latest one](https://github.com/mcfoxcraft/MineWars-Pack/releases/latest)**. Its notes have the SHA-1 and the lines for
`server.properties`. For Java 1.21.4 and newer, and for Bedrock.

| file | what it is | where it goes |
|---|---|---|
| `minewars-resourcepack.zip`, `.sha1` | the pack for Java | `server.properties`, below |
| `minewars-bedrock-vX.Y.Z.mcpack` | the icons for Bedrock | Geyser's `packs/` |
| `minewars-bedrock-music-vX.Y.Z.mcpack` | music and signals for Bedrock | Geyser's `packs/` |
| `geyser_mappings_minewars.json` | which item is which icon | Geyser's `custom_mappings/` |

## Serving it

```properties
resource-pack=https://github.com/mcfoxcraft/MineWars-Pack/releases/download/vX.Y.Z/minewars-resourcepack.zip
resource-pack-sha1=the SHA-1 from that release
resource-pack-id=b48ba020-7fdd-3439-bcb9-18ea951b9392
require-resource-pack=false
```

The Mine Wars plugin needs `pack.mode: included` with it, and `bedrock.icons` and `bedrock.music` once the Bedrock files are
with Geyser.

`resource-pack-id` is the same value the other Foxcraft servers use, so switching servers replaces the pack instead of
stacking a second one on it.

## Credits

The music was written for this game. Its instruments are from the FluidR3 GM sound font by Frank Wen (MIT licence).
