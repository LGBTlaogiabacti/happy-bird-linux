# happy-bird-linux

Linux packages for **Happy Bird v2.4.0** (Shop & Inventory update), for
x86_64/amd64 systems.

## Download

- [happybird_2.4.0_amd64.deb](happybird_2.4.0_amd64.deb) — Debian/Ubuntu package
- [HappyBird-2.4.0-x86_64.AppImage](HappyBird-2.4.0-x86_64.AppImage) — portable AppImage

## Install the Debian package

```bash
sudo apt install ./happybird_2.4.0_amd64.deb
happybird
```

Uninstall with `sudo apt remove happybird`.

## Run the AppImage

```bash
chmod +x HappyBird-2.4.0-x86_64.AppImage
./HappyBird-2.4.0-x86_64.AppImage
```

If FUSE is unavailable:

```bash
./HappyBird-2.4.0-x86_64.AppImage --appimage-extract-and-run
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

- `happybird_2.4.0_amd64.deb`: `7f98e07a9586048ced1f66607c9ffc4c9bc0a7f790ffb5888e7bd1d3878101d1`
- `HappyBird-2.4.0-x86_64.AppImage`: `ae0bd95871e8053a1d3a056bfa46552e3149c250fe6ae73509ef839824b0b5ae`
