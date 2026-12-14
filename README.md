<div align="center">

# VENTOY / DOT THEMES

### Five boot screens. One drive. A different look at every start.

Original, black-first GRUB themes for Ventoy, built around dot-matrix lettering,
fine-line graphics, and a single signal-red accent.

`9 DISPLAY MODES`  /  `RANDOM THEME SELECTION`  /  `EXACT RESOLUTION MATCH`

</div>

---

## Five visual systems

<table>
  <tr>
    <td width="50%" align="center">
      <img src="theme/ventoy-dot-blueprint/ventoy-dot-blueprint/preview.png" alt="Engineering Blueprint theme preview" width="100%">
      <br><strong>01 / ENGINEERING BLUEPRINT</strong><br>
      <sub>Exploded-view line art, drafting marks, and a technical instrument-panel feel.</sub>
      <details><summary>View 4K-scale preview</summary><img src="theme/ventoy-dot-blueprint/ventoy-dot-blueprint/preview_4k.png" alt="Engineering Blueprint preview enlarged 2x for 4K layout comparison" width="100%"></details>
    </td>
    <td width="50%" align="center">
      <img src="theme/ventoy-dot-boot-sequence/ventoy-dot-boot-sequence/preview.png" alt="Boot Sequence theme preview" width="100%">
      <br><strong>02 / BOOT SEQUENCE</strong><br>
      <sub>Startup telemetry, progress indicators, and a ready-state display.</sub>
      <details><summary>View 4K-scale preview</summary><img src="theme/ventoy-dot-boot-sequence/ventoy-dot-boot-sequence/preview_4k.png" alt="Boot Sequence preview enlarged 2x for 4K layout comparison" width="100%"></details>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="theme/ventoy-dot-glyph-core/ventoy-dot-glyph-core/preview.png" alt="Glyph Core theme preview" width="100%">
      <br><strong>03 / GLYPH CORE</strong><br>
      <sub>A dot-grid interface framed by circular system markings.</sub>
      <details><summary>View 4K-scale preview</summary><img src="theme/ventoy-dot-glyph-core/ventoy-dot-glyph-core/preview_4k.png" alt="Glyph Core preview enlarged 2x for 4K layout comparison" width="100%"></details>
    </td>
    <td width="50%" align="center">
      <img src="theme/ventoy-dot-menu/ventoy-dot-menu/preview.png" alt="Menu theme preview" width="100%">
      <br><strong>04 / MENU</strong><br>
      <sub>A spacious, quiet layout with a precise red selection marker.</sub>
      <details><summary>View 4K-scale preview</summary><img src="theme/ventoy-dot-menu/ventoy-dot-menu/preview_4k.png" alt="Menu preview enlarged 2x for 4K layout comparison" width="100%"></details>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="theme/ventoy-dot-minimal-oled/ventoy-dot-minimal-oled/preview.png" alt="Minimal OLED theme preview" width="100%">
      <br><strong>05 / MINIMAL OLED</strong><br>
      <sub>A restrained, near-black interface designed to keep the screen calm.</sub>
      <details><summary>View 4K-scale preview</summary><img src="theme/ventoy-dot-minimal-oled/ventoy-dot-minimal-oled/preview_4k.png" alt="Minimal OLED preview enlarged 2x for 4K layout comparison" width="100%"></details>
    </td>
    <td width="50%" align="center">
      <strong>BUILT FOR THE BOOT MENU</strong><br><br>
      Five distinct layouts share one visual language: high-contrast type,
      custom OS icons, folder view, and matching 1080p and 4K artwork.
    </td>
  </tr>
</table>

## Boot behavior

The included [`ventoy.json`](ventoy.json) is set up to:

- Randomly select one of the five themes each time Ventoy starts.
- Detect the available graphics mode with `gfxmode: "max"`.
- Match the detected mode with Ventoy's exact-path `resolution_fit`.
- Let you temporarily switch themes from **F5 Tools → Theme Select**.

Supported modes:

| Detected mode | Theme layout |
|---|---|
| `1366x768`, `1600x900` | 1080p |
| `1920x1080` | 1080p |
| `2560x1080`, `2560x1440`, `2560x1600`, `3440x1440`, `3840x1600` | 1080p |
| `3840x2160` | 4K |

Ventoy matches resolutions exactly. Other modes need a corresponding
resolution-named theme path added to `ventoy.json`. The 4K-scale preview images
are 2x enlargements of the supplied previews for layout comparison, not native
4K captures.

## Install

### Fresh install

1. Back up the existing `/ventoy/ventoy.json`, if present.
2. Copy this repository's `theme` folder into the Ventoy partition's `/ventoy/`
   directory.
3. Copy this repository's `ventoy.json` to `/ventoy/ventoy.json`.

The bundled configuration includes ISO aliases specific to this setup. If your
ISO names differ, keep your own `ventoy.json` and use the merge instructions
below instead of replacing it.

### Existing Ventoy setup

Copy the `theme` folder into `/ventoy/`, then merge the `theme` object from this
repository's `ventoy.json` into your existing file. Keep your existing menu
aliases, classes, control settings, and other local options unless you
specifically want to replace them. The included configuration contains
machine-specific ISO aliases.

Keep the theme folder structure intact:

```text
/ventoy/
├── ventoy.json
└── theme/
    ├── ventoy-dot-blueprint/
    │   └── ventoy-dot-blueprint/
    ├── ventoy-dot-boot-sequence/
    │   └── ventoy-dot-boot-sequence/
    ├── ventoy-dot-glyph-core/
    │   └── ventoy-dot-glyph-core/
    ├── ventoy-dot-menu/
    │   └── ventoy-dot-menu/
    └── ventoy-dot-minimal-oled/
        └── ventoy-dot-minimal-oled/
```

## Credits and licensing

Theme artwork and icons are covered by [`LICENSE-ART`](LICENSE-ART). Project
code and configuration are covered by [`LICENSE`](LICENSE). The Inter font
license is included in each theme's `fonts` directory.
