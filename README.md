# MaceSMP texture pack

Custom textures for the 12 Maces of the MaceSMP plugin (Minecraft 1.21.11).

Every push to `main` builds the pack and publishes it as the `pack-latest` release.

Download URL (use this in the plugin's `config.yml`):

    https://github.com/n23dev-lol/MaceSMPTexturePack/releases/download/pack-latest/MaceSMP-pack.zip

The SHA-1 of the current zip is written in the release notes.

## Files
- `assets/macesmp/textures/item/<ability>.png` - 32x32 textures
- `assets/macesmp/models/item/<ability>.json` - item models
- `assets/macesmp/items/<ability>.json` - item definitions, selected by the plugin through the `item_model` component

Abilities: spear, teleport, shieldbreaker, tomahawk, tank, thunder, blast, vampire, anchor, stonewall, sovereign, cursed_domain.

To change a texture, replace its PNG (keep the name) and push.
