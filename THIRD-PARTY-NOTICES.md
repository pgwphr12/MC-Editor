# Minecraft default Steve texture

MC Editor includes the original default Steve (wide/classic) PNG
from the user's installed Minecraft Java Edition 1.21.11 client:

`assets/minecraft/textures/entity/player/wide/steve.png`

The PNG is unchanged. `assets/provenance.json` records its SHA-256.
`default-skin.js` also embeds the PNG and its decoded RGBA pixels for offline startup.
The embedded texture data and `assets/steve.png` belong to Mojang AB / Microsoft
and are **not** licensed under this editor's MIT license.

Including attribution does not itself
grant permission for public redistribution of Minecraft assets.

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

References:
- https://www.minecraft.net/en-us/usage-guidelines
- https://www.minecraft.net/en-us/article/what-is-minecraft-skin

## Downloaded Chromium runtime

The small launcher downloads official Electron v45.5.0 Windows x64 binaries (MIT Electron plus Chromium and its third-party components). The original runtime LICENSE and LICENSES.chromium.html are provided in the verified runtime cache; the Electron MIT notice is also included next to MCEditor.exe. LICENSE-editor-MIT.txt applies only to the editor code, not to all runtime components or Minecraft assets. runtime-provenance.json records the official asset URL and SHA-256. Electron source/releases: https://github.com/electron/electron/releases/tag/v45.5.0 .

## MC Editor resource pack support

fflate 0.8.3 is used for ZIP/deflate support (MIT, copyright Arjun Barrett). LICENSE-fflate.txt is provided next to MCEditor.exe and vendor/LICENSE-fflate.txt in the owner source. The basic pack catalog is taken from the user-specified Texture-Packs.com default-pack page (checked 2026-11-28). Actual default resource ZIPs/textures are downloaded on user request into the user's local cache and are NOT included in the program ZIP. Their original notices and metadata are preserved. They remain separate from the editor MIT license.

