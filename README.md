# happy-bird-linux

Linux packages for **Happy Bird**, for x86_64/amd64 systems.

## Downloads

| Version | Debian package | AppImage |
|---|---|---|
| 2.4.1 | [happybird_2.4.1_amd64.deb](happybird_2.4.1_amd64.deb) | [HappyBird-2.4.1-x86_64.AppImage](HappyBird-2.4.1-x86_64.AppImage) |
| 2.4.0 | [happybird_2.4.0_amd64.deb](happybird_2.4.0_amd64.deb) | [HappyBird-2.4.0-x86_64.AppImage](HappyBird-2.4.0-x86_64.AppImage) |

Version 2.4.1 is the **Shop & Inventory Audio update**, with bundled
`systems/` modules, `data/` JSON files, `assets/audio/shop/` sounds, and the
Python runtime.

## Install the Debian package

```bash
sudo apt install ./happybird_2.4.1_amd64.deb
happybird
```

Uninstall with `sudo apt remove happybird`. The Debian packages share the
package name `happybird`, so installing one replaces the other.

## Run the AppImage

```bash
chmod +x HappyBird-2.4.1-x86_64.AppImage
./HappyBird-2.4.1-x86_64.AppImage
```

If FUSE is unavailable:

```bash
./HappyBird-2.4.1-x86_64.AppImage --appimage-extract-and-run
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

- `happybird_2.4.1_amd64.deb`: `c82ee839bbee0ac79c9df179d103ece64a45949582f0e9b25cd1448ada53cdd2`
- `HappyBird-2.4.1-x86_64.AppImage`: `53c216aad6df9fd8e3c0741760d5c9bd1ab4e70ef73e7ed402c7f00d20630bd2`
