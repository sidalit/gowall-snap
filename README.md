<div align="center">

<img src="snap/gui/gowall.png" alt="Gowall logo" width="128" />

# Gowall

**Recolor wallpapers to a theme and process images from the terminal.**

[![gowall](https://snapcraft.io/gowall/badge.svg)](https://snapcraft.io/gowall)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64, arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Gowall](https://github.com/Achno/gowall), an image tool that converts wallpapers to color themes and also extracts palettes, compresses images, removes backgrounds and reads text.

</div>

---

## Getting Started

<a href="https://snapcraft.io/gowall"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install gowall
gowall convert wallpaper.png -t catppuccin --output ~/Pictures/gowall
```

Run `gowall list` to see the themes. Process folders with `--dir`, and use `gowall --help` for the other commands. The snap includes `pngquant` for PNG compression and Tesseract with English data for OCR.

## Configure

There are no `snap set` options. Gowall reads `~/snap/gowall/current/.config/gowall/config.yml`, and API keys for vision-model OCR from `~/snap/gowall/current/.gowall/.env`. Inside these files, `~` means `~/snap/gowall/current`.

| Setting | Accepted values | Default |
| --- | --- | --- |
| `OutputFolder` | An absolute folder path, such as `/home/alice/Pictures/gowall` | `~/snap/gowall/current/Pictures/gowall` |
| `EnableImagePreviewing` | `true`, `false` | `true` |
| `InlineImagePreview` | `true`, `false` | `false` |
| `themes` | Custom themes, see the [theme guide](https://achno.github.io/gowall-docs/themes) | None |

For images on removable storage:

```bash
sudo snap connect gowall:removable-media
```

## Limitations

- Without `--output` or `OutputFolder`, results are saved under `~/snap/gowall/current/Pictures/gowall`.
- Image upscaling is unavailable. It downloads an amd64-only Vulkan program that strict confinement cannot run with host GPU drivers.
- GIF previews need the host's `kitty icat`, and the `chafa` preview backend is not included. Other previews open in your default image viewer.
- Images must be in a normal folder under your home directory or on connected removable storage. Hidden folders directly under your home directory are not accessible.
- A configuration in the host's `~/.config/gowall` is not read.

## Build

```bash
git clone https://github.com/sidalit/gowall-snap.git
cd gowall-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/gowall-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/Achno/gowall/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/gowall-snap/blob/main/LICENSE).
