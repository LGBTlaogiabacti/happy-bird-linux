# happy-bird-linux

Linux packages for **Happy Bird**, for x86_64/amd64 systems.

## Downloads

| Version | Debian package | AppImage |
|---|---|---|
| 2.9.0 | [happybird_2.9.0_amd64.deb](happybird_2.9.0_amd64.deb) | [HappyBird-2.9.0-x86_64.AppImage](HappyBird-2.9.0-x86_64.AppImage) | **Latest** |
| 2.8.2 | [happybird_2.8.2_amd64.deb](happybird_2.8.2_amd64.deb) | [HappyBird-2.8.2-x86_64.AppImage](HappyBird-2.8.2-x86_64.AppImage) |
| 2.8.1 | [happybird_2.8.1_amd64.deb](happybird_2.8.1_amd64.deb) | [HappyBird-2.8.1-x86_64.AppImage](HappyBird-2.8.1-x86_64.AppImage) |
| 2.8.0 | [happybird_2.8.0_amd64.deb](happybird_2.8.0_amd64.deb) | [HappyBird-2.8.0-x86_64.AppImage](HappyBird-2.8.0-x86_64.AppImage) |
| 2.7.0 | [happybird_2.7.0_amd64.deb](happybird_2.7.0_amd64.deb) | [HappyBird-2.7.0-x86_64.AppImage](HappyBird-2.7.0-x86_64.AppImage) |
| 2.6.0 | [happybird_2.6.0_amd64.deb](happybird_2.6.0_amd64.deb) | [HappyBird-2.6.0-x86_64.AppImage](HappyBird-2.6.0-x86_64.AppImage) |
| 2.5.0 | [happybird_2.5.0_amd64.deb](happybird_2.5.0_amd64.deb) | [HappyBird-2.5.0-x86_64.AppImage](HappyBird-2.5.0-x86_64.AppImage) |
| 2.4.1 | [happybird_2.4.1_amd64.deb](happybird_2.4.1_amd64.deb) | [HappyBird-2.4.1-x86_64.AppImage](HappyBird-2.4.1-x86_64.AppImage) |
| 2.4.0 | [happybird_2.4.0_amd64.deb](happybird_2.4.0_amd64.deb) | [HappyBird-2.4.0-x86_64.AppImage](HappyBird-2.4.0-x86_64.AppImage) |

All packages are for x86_64/amd64 Linux and store saves, ghost replays and
downloaded content in `${XDG_DATA_HOME:-~/.local/share}/happybird/`.

Newer versions:

- **2.9.0** — Showtime (Game Over RUN STATS card with hero Points, Combo/Perfect/Passes tiles and Bonus/Mult chips, redesigned Magnet field/links/badge visuals, start-screen weather row clear of the Profile button). Gameplay, prices and saves unchanged.
- **2.8.2** — Storefront (Shop/Inventory redesign with larger text and cards, striped awning and SHOP | INVENTORY switch, bottom-docked notice ribbon, side-by-side page transitions, FILTERS sheet, inventory showcase, redesigned buy dialog and daily reward tiles). Gameplay, prices and saves unchanged.
- **2.8.1** — Interface Refinement (notice placement, shared tabs/key hints, icon tooltips, shop polish).
- **2.8.0** — Premium Interface (tabbed Settings, shared menu styling, screen transitions, redesigned pause card).
- **2.7.0** — Performance & Smoothness (`SaveWriter`, `FramePacer`, `request_fine_timer`, lower memory use).
- **2.6.0** — Audio Settings (0–100 volume sliders, rain 20 % quieter) and the Gameplay Items / loadout stage; bundles the Ed25519 `cryptography` package for signed online manifests.
- **2.5.0** — Online Content & Dynamic Cosmetics (the shipped config uses the placeholder endpoint `YOUR_OFFICIAL_DOMAIN`, so no remote requests happen).
- **2.4.1** — Shop & Inventory Audio update, with bundled `systems/` modules, `data/` JSON files, `assets/audio/shop/` sounds, and the Python runtime.

## Install the Debian package

```bash
sudo apt install ./happybird_2.9.0_amd64.deb
happybird
```

Uninstall with `sudo apt remove happybird`. The Debian packages share the
package name `happybird`, so installing one replaces the other. Use the
AppImages to run several versions side by side.

## Run the AppImage

```bash
chmod +x HappyBird-2.9.0-x86_64.AppImage
./HappyBird-2.9.0-x86_64.AppImage
```

If FUSE is unavailable:

```bash
./HappyBird-2.9.0-x86_64.AppImage --appimage-extract-and-run
```

## Saves

Packaged builds save to:

```
${XDG_DATA_HOME:-~/.local/share}/happybird/happybird_save.json
```

## Checksums

```bash
sha256sum -c SHA256SUMS
```

- `happybird_2.9.0_amd64.deb`: `6c576c7c2dd07b51939082781dfee1e95d3b30752cc2b565735da6c8e2e025cd`
- `HappyBird-2.9.0-x86_64.AppImage`: `71c0888014a4874cd1cd13281e17645e593d16e82405bf663529fd4928813dce`
- `happybird_2.8.2_amd64.deb`: `486f21311f4616f03d62652f0079f2d93ebb4daf9d03c9f3b0c928c646852d70`
- `HappyBird-2.8.2-x86_64.AppImage`: `588e4edc2643c955cba47ec3842b64f6e1d540b3d7ab202cd0b607a85d9b64ee`
- `happybird_2.8.1_amd64.deb`: `4d3fdfb83cd33ac0010b63d4a23561b4f20690ef8a0991d18a283f9a39450d7e`
- `HappyBird-2.8.1-x86_64.AppImage`: `c42056027e08bed5a1545b07b0f564014de58e4b39ab99b8049c36050b019dcc`
- `happybird_2.8.0_amd64.deb`: `3ef750f3981f52643f1080733dad161bc96beb90c25058592adda22334e90370`
- `HappyBird-2.8.0-x86_64.AppImage`: `768f35ff16c77aa9c31c3d2f131c631c503587b9fca5d939e3ccbf09c5d9873b`
- `happybird_2.7.0_amd64.deb`: `dbc2522c7f2984cf9c1cc7e23e454e7427ac689b961285101f32d656cd0a8273`
- `HappyBird-2.7.0-x86_64.AppImage`: `009b82041e187d394d3b3e9bd3100ad2532818e1b8095268c50c62a11ec6c772`
- `happybird_2.6.0_amd64.deb`: `d94a558d7626f790921c078f53822052c9e406b3e610ad5b22b00aed3f8e1cc0`
- `HappyBird-2.6.0-x86_64.AppImage`: `cedbbd672afd3408d1e4a7dc2ce05404f8acf10abb0bcc1dd912e6f6b71c8648`
- `happybird_2.5.0_amd64.deb`: `1a15e6e43dcc7f09ae165357b5b28e5b78966ec354142ab845cdb2f7923d5963`
- `HappyBird-2.5.0-x86_64.AppImage`: `5bc92c94239f698fffcae69f2eef662f19d4b0c0ece84eb2d2d04b6e07b4e999`
- `happybird_2.4.1_amd64.deb`: `c82ee839bbee0ac79c9df179d103ece64a45949582f0e9b25cd1448ada53cdd2`
- `HappyBird-2.4.1-x86_64.AppImage`: `53c216aad6df9fd8e3c0741760d5c9bd1ab4e70ef73e7ed402c7f00d20630bd2`
- `happybird_2.4.0_amd64.deb`: `7f98e07a9586048ced1f66607c9ffc4c9bc0a7f790ffb5888e7bd1d3878101d1`
- `HappyBird-2.4.0-x86_64.AppImage`: `ae0bd95871e8053a1d3a056bfa46552e3149c250fe6ae73509ef839824b0b5ae`
