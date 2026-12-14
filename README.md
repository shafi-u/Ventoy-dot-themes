<div align="center">

# VENTOY / DOT THEMES

### Five boot screens. One drive. A different look at every start.

Original, black-first GRUB themes for Ventoy, built around dot-matrix lettering,
fine-line graphics, and a single signal-red accent.

`1920x1080`  /  `3840x2160`  /  random theme selection  /  resolution fit

</div>

---

## Five visual systems

<table>
  <tr>
    <td width="50%" align="center">
      <img src="theme/ventoy-dot-blueprint/ventoy-dot-blueprint/preview.png" alt="Engineering Blueprint theme preview" width="100%">
      <br><strong>01 / ENGINEERING BLUEPRINT</strong><br>
      <sub>Exploded-view line art, drafting marks, and a technical instrument-panel feel.</sub>
    </td>
    <td width="50%" align="center">
      <img src="theme/ventoy-dot-boot-sequence/ventoy-dot-boot-sequence/preview.png" alt="Boot Sequence theme preview" width="100%">
      <br><strong>02 / BOOT SEQUENCE</strong><br>
      <sub>Startup telemetry, progress indicators, and a ready-state display.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="theme/ventoy-dot-glyph-core/ventoy-dot-glyph-core/preview.png" alt="Glyph Core theme preview" width="100%">
      <br><strong>03 / GLYPH CORE</strong><br>
      <sub>A dot-grid interface framed by circular system markings.</sub>
    </td>
    <td width="50%" align="center">
      <img src="theme/ventoy-dot-menu/ventoy-dot-menu/preview.png" alt="Menu theme preview" width="100%">
      <br><strong>04 / MENU</strong><br>
      <sub>A spacious, quiet layout with a precise red selection marker.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="theme/ventoy-dot-minimal-oled/ventoy-dot-minimal-oled/preview.png" alt="Minimal OLED theme preview" width="100%">
      <br><strong>05 / MINIMAL OLED</strong><br>
      <sub>A restrained, near-black interface designed to keep the screen calm.</sub>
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
- Pick a matching 1080p or 4K theme variant using Ventoy's `resolution_fit`.
- Let you temporarily switch themes from **F5 Tools → Theme Select**.

Ventoy matches the configured theme paths to `1920x1080` or `3840x2160`.
Other detected resolutions may not match either variant.

## Install

Copy this repository's `theme` folder to the Ventoy partition's `/ventoy/`
directory, then copy `ventoy.json` to `/ventoy/ventoy.json`. Keep the folder
structure intact:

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

The JSON also contains menu aliases for this Ventoy setup. Merge its `theme`,
`menu_alias`, and related settings with your existing configuration if you need
to preserve other local Ventoy options.

## Credits and licensing

Theme artwork and icons are covered by [`LICENSE-ART`](LICENSE-ART). Project
code and configuration are covered by [`LICENSE`](LICENSE). The Inter font
license is included in each theme's `fonts` directory.
