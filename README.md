# Ventoy Dot V3

Five separate Ventoy themes in one pack. Monochrome OLED look, dot matrix type, engineering line work and a single red accent. Each theme is a self-contained folder with its own background, fonts, icons and a ready-to-use `ventoy.json` with folders and clean names, so you install only the one you want.

A fan-made design inspired by Nothing: the dot matrix type, monochrome OLED black and single red accent follow the design language of Nothing Phone, Nothing OS and Nothing Ear, along with Teenage Engineering and Braun industrial design. All artwork and fonts are original work made for this pack. Made for Ventoy only: the themes use Ventoy's theme plugin and are not meant for plain GRUB.

This is a fan project, not affiliated with or endorsed by Nothing Technology, Ventoy, Microsoft or any Linux distribution. Operating systems are identified by original dot matrix codes instead of their logos.

## The themes

| Theme folder | Look |
|---|---|
| `ventoy-dot-glyph-core` | Glyph Core. Centered panel over giant dot matrix wordmark, grid and status labels. |
| `ventoy-dot-blueprint` | Engineering Blueprint. Exploded device drawing and engineering notes behind a centered panel. |
| `ventoy-dot-boot-sequence` | Boot Sequence. Boot log and progress ring behind a centered panel. |
| `ventoy-dot-minimal-oled` | Minimal OLED. Almost empty black screen with tiny design elements. |
| `ventoy-dot-menu` | Menu. Left aligned list with wordmark top left and arcs on the right. |

### Glyph Core

![Glyph Core](ventoy-dot-glyph-core/preview.png)

### Engineering Blueprint

![Engineering Blueprint](ventoy-dot-blueprint/preview.png)

### Boot Sequence

![Boot Sequence](ventoy-dot-boot-sequence/preview.png)

### Minimal OLED

![Minimal OLED](ventoy-dot-minimal-oled/preview.png)

### Menu

![Menu](ventoy-dot-menu/preview.png)

Screenshots were rendered by GRUB 2.12 in a virtual machine from each theme's own files. Ventoy-only lines were stubbed (the hotkey text is sample text) and Ventoy's version text is not shown. Further previews are in `extras/`.

## Installation

1. Copy one theme folder, for example `ventoy-dot-glyph-core`, to `ventoy/theme/` on the large data partition of the Ventoy drive (create the folders if they do not exist). The result must be `/ventoy/theme/ventoy-dot-glyph-core/theme.txt`.
2. Create the folders `Linux`, `Windows`, `Utilities` and `Other` at the top level of the same partition and move your ISOs into them, keeping the file names exactly as listed under "Folders and clean names" below.
3. Copy `ventoy.json` from the theme folder to `/ventoy/ventoy.json`. On a 4K screen copy `ventoy_4k.json` instead and name it `ventoy.json`.
4. Boot from the USB drive. The menu opens in folder view and shows names such as "Pop!_OS" with no `.iso`.

Needs Ventoy 1.0.62 or later. If you already have a `ventoy.json`, back it up and copy the `control`, `theme`, `menu_alias` and `menu_class` blocks from the theme's file into yours.

```
USB data partition
├── ventoy/
│   ├── ventoy.json          copied from the theme folder
│   └── theme/
│       └── ventoy-dot-glyph-core/
├── Linux/       (10 ISOs)
├── Windows/     (1 ISO)
└── Utilities/   (5 ISOs)
```

To change looks, delete the theme folder, copy another one in, and replace `ventoy.json`.

### First boot checklist

* The hotkey line and Ventoy's version text at the bottom do not overlap.
* Every ISO shows its icon and the selected row is white with black text.
* Scrolling reaches the last entry.
* If you use Legacy BIOS machines, check one.

## Resolutions

Each theme ships `ventoy.json` and `theme.txt` for 1080p, and `ventoy_4k.json` and `theme_4k.txt` for 4K, with matching fonts and backgrounds. Row icons are 64 px at 1080p and 128 px at 4K. 1080p loads faster and is the safest choice, including on many 4K monitors.

## Folders and clean names

`ventoy.json` has four blocks:

* `control` opens the menu in folder (tree) view. Press F3 to switch to a flat list.
* `theme` points at the theme and its three fonts.
* `menu_alias` gives each folder and each ISO its display name. It already holds your 16 ISOs plus a conventional name for every system in the list below, for example `/Linux/Fedora Silverblue.iso` shows as "Fedora Silverblue" and `/Other/FreeBSD.iso` as "FreeBSD". Ventoy has no setting that hides file extensions everywhere, so every ISO gets its own alias by exact path. That is how `.iso` disappears.
* `menu_class` has 1369 rules: three folder icons first, then filename rules that pick an icon.

Shortened:

```json
{
  "control": [
    {
      "VTOY_DEFAULT_MENU_MODE": "1"
    },
    {
      "VTOY_TREE_VIEW_MENU_STYLE": "1"
    }
  ],
  "theme": {
    "file": "/ventoy/theme/ventoy-dot-glyph-core/theme.txt",
    "gfxmode": "1920x1080",
    "display_mode": "GUI",
    "ventoy_left": "4%",
    "ventoy_top": "95%",
    "ventoy_color": "#CFCFCF",
    "fonts": [
      "/ventoy/theme/ventoy-dot-glyph-core/fonts/menu-1080.pf2",
      "/ventoy/theme/ventoy-dot-glyph-core/fonts/small-1080.pf2",
      "/ventoy/theme/ventoy-dot-glyph-core/fonts/dot-1080.pf2"
    ]
  },
  "menu_alias": [
    {
      "dir": "/Linux",
      "alias": "Linux"
    },
    {
      "image": "/Linux/Pop!.iso",
      "alias": "Pop!_OS"
    }
  ],
  "menu_class": [
    {
      "dir": "/Linux",
      "class": "folder-linux"
    },
    {
      "key": "Windows 11",
      "class": "windows11"
    },
    {
      "key": "Ubuntu",
      "class": "ubuntu"
    }
  ]
}
```

Expected layout and names:


| Path | Menu name | Icon |
|---|---|---|
| `/Linux/AnduinOS.iso` | AnduinOS | `anduinos.png` |
| `/Linux/Fedora.iso` | Fedora | `fedora.png` |
| `/Linux/Neon.iso` | KDE neon | `kde-neon.png` |
| `/Linux/Omarchy.iso` | Omarchy | `omarchy.png` |
| `/Linux/openSUSE.iso` | openSUSE | `opensuse.png` |
| `/Linux/Pop!.iso` | Pop!_OS | `popos.png` |
| `/Linux/Tuxedo.iso` | TUXEDO OS | `tuxedo.png` |
| `/Linux/Ubuntu.iso` | Ubuntu | `ubuntu.png` |
| `/Linux/Ultramarine Gnome 44.iso` | Ultramarine GNOME 44 | `ultramarine-gnome.png` |
| `/Linux/Ultramarine KDE Plasma.iso` | Ultramarine KDE Plasma | `ultramarine-kde.png` |
| `/Windows/Windows 11.iso` | Windows 11 | `windows11.png` |
| `/Utilities/Dr.Parted.iso` | Dr.Parted | `drparted.png` |
| `/Utilities/GParted.iso` | GParted | `gparted.png` |
| `/Utilities/MT Partition.iso` | MiniTool Partition Wizard | `partitionwizard.png` |
| `/Utilities/System Rescue.iso` | SystemRescue | `systemrescue.png` |
| `/Utilities/Ventoy.iso` | Ventoy | `ventoy.png` |

## Icon mapping

* Ventoy searches the file name (not the folder) for each `key`. Matching is case sensitive.
* The first match in the list wins, so specific names sit above general ones (`Kubuntu` above `ubuntu`, `Omarchy` above `Arch`, custom Windows builds above `Windows 11`).
* The icon is `icons/<class>.png` (256x256, transparent).
* Unmatched files use Ventoy's built-in classes: `vtoyiso`, `vtoyimg`, `vtoywim`, `vtoyefi`, `vtoyvhd`, `vtoyvtoy`, `vtoydir`, `vtoyret`.
* VHD and VHDX share `vtoyvhd`. `vhdx.png` can be mapped manually, for example `{"key": ".vhdx", "class": "vhdx"}` placed first.
* Display names come from `menu_alias`. Ventoy has no switch to hide the `.iso` extension, so each file gets an alias with its exact path. Do not rename the files.

### Adding a new ISO

Put it in the right folder, then add one line to `menu_alias` so its extension is hidden:

```json
{ "image": "/Linux/Debian 13.iso", "alias": "Debian 13" }
```

Its icon is picked automatically if the file name contains a known system name. Without an alias it still works, but shows the full file name.

**Easier: use the scanner.** `ventoy_alias_scan.py` (in every theme folder, standard Python 3 only) walks the drive, finds every ISO, IMG, WIM, VHD, VHDX and EFI file, picks a clean name from the same catalog the icons use, and writes the `menu_alias` entries for you:

```
python3 ventoy_alias_scan.py E:\                 # preview, nothing is written
python3 ventoy_alias_scan.py E:\ --write         # merge into E:\ventoy\ventoy.json, keeps a .bak copy
python3 ventoy_alias_scan.py E:\ --label "Fedora-Silverblue-41.iso=Silverblue 41"
```

Run it again after adding or renaming files. Other keys in `ventoy.json` are left alone.

Add an icon mapping near the top of `menu_class`:

```json
{ "key": "MyTool", "class": "tools" }
```

## Supported systems (397 icons)

![Icon set](extras/icon_set.png)

### Linux

Covers mainstream, Arch, Debian, Ubuntu, Fedora, SUSE and enterprise families, independent and source-based systems, appliance and media systems, and immutable or atomic ones: Fedora Silverblue, Kinoite, Sericea, Onyx, CoreOS and IoT, Universal Blue (Bluefin, Aurora, Bazzite), openSUSE Aeon, Kalpa and MicroOS, Vanilla OS, blendOS, NixOS, GNOME OS, KDE Linux, Endless OS, SteamOS, Talos, Flatcar, Kairos and more. Specific names are matched before general ones, so `Fedora-Silverblue` gets the Silverblue icon, not Fedora.

| Class (icon file) | System | Filename contains |
|---|---|---|
| `ultramarine-gnome` | Ultramarine GNOME | `Ultramarine Gnome` |
| `ultramarine-kde` | Ultramarine KDE Plasma | `Ultramarine KDE`, `ultramarine-plasma` |
| `ultramarine` | Ultramarine | `Ultramarine` |
| `nobara` | Nobara | `Nobara` |
| `bazzite-dx` | Bazzite DX | `Bazzite-DX` |
| `bazzite` | Bazzite | `Bazzite` |
| `silverblue` | Fedora Silverblue | `Silverblue` |
| `kinoite` | Fedora Kinoite | `Kinoite` |
| `sericea` | Fedora Sway Atomic | `Sericea`, `Sway-Atomic` |
| `onyx` | Fedora Budgie Atomic | `Onyx`, `Budgie-Atomic` |
| `bluefin` | Bluefin | `Bluefin` |
| `aurora` | Aurora | `Aurora` |
| `universal-blue` | Universal Blue | `Universal-Blue`, `ublue` |
| `fedora-coreos` | Fedora CoreOS | `Fedora-CoreOS` |
| `fedora-iot` | Fedora IoT | `Fedora-IoT` |
| `fedora-asahi` | Fedora Asahi Remix | `Asahi` |
| `fedora-server` | Fedora Server | `Fedora-Server` |
| `fedora-silverblue-secure` | secureblue | `secureblue` |
| `wayblue` | wayblue | `wayblue` |
| `cosmic-atomic` | COSMIC Atomic | `cosmic-atomic` |
| `rakuos` | RakuOS | `RakuOS` |
| `anatase` | Anatase | `Anatase` |
| `bootc` | bootc image | `bootc` |
| `fedora` | Fedora | `Fedora` |
| `ubuntu-touch` | Ubuntu Touch | `Ubuntu-Touch`, `UBports` |
| `ubuntu-sway` | Ubuntu Sway | `Ubuntu-Sway` |
| `ubuntu-lomiri` | Ubuntu Lomiri | `Ubuntu-Lomiri`, `Lomiri` |
| `ubuntu-core` | Ubuntu Core | `Ubuntu-Core` |
| `ubuntu-dde` | Ubuntu DDE | `Ubuntu-DDE` |
| `ubuntu-server` | Ubuntu Server | `Ubuntu-Server`, `ubuntu-live-server` |
| `ubuntu-pro` | Ubuntu Pro | `Ubuntu-Pro` |
| `ubuntu-budgie` | Ubuntu Budgie | `ubuntu-budgie` |
| `ubuntu-studio` | Ubuntu Studio | `ubuntustudio` |
| `ubuntu-kylin` | Ubuntu Kylin | `ubuntukylin` |
| `edubuntu` | Edubuntu | `Edubuntu` |
| `ubuntu-mate` | Ubuntu MATE | `ubuntu-mate` |
| `ubuntu-unity` | Ubuntu Unity | `ubuntu-unity` |
| `ubuntu-cinnamon` | Ubuntu Cinnamon | `ubuntucinnamon` |
| `kubuntu` | Kubuntu | `Kubuntu` |
| `xubuntu` | Xubuntu | `Xubuntu` |
| `lubuntu` | Lubuntu | `Lubuntu` |
| `rhino-linux` | Rhino Linux | `Rhino` |
| `anduinos` | AnduinOS | `AnduinOS`, `Anduin` |
| `tuxedo` | TUXEDO OS | `Tuxedo` |
| `popos` | Pop!_OS | `Pop!`, `Pop_OS` |
| `kde-neon` | KDE neon | `Neon` |
| `zorin` | Zorin OS | `Zorin` |
| `elementary` | elementary OS | `elementary` |
| `lmde` | LMDE | `LMDE` |
| `mint` | Linux Mint | `linuxmint`, `Mint` |
| `ubuntu` | Ubuntu | `Ubuntu` |
| `mx-linux` | MX Linux | `MX-`, `MX Linux` |
| `spirallinux` | SpiralLinux | `SpiralLinux`, `Spiral` |
| `deepin` | deepin | `deepin` |
| `kali` | Kali Linux | `Kali` |
| `parrot` | Parrot OS | `Parrot` |
| `steamos` | SteamOS | `SteamOS`, `steamdeck` |
| `blendos` | blendOS | `blendOS` |
| `siduction` | siduction | `siduction` |
| `bunsenlabs` | BunsenLabs | `BunsenLabs` |
| `netrunner` | Netrunner | `Netrunner` |
| `knoppix` | Knoppix | `Knoppix` |
| `grml` | Grml | `grml` |
| `finnix` | Finnix | `Finnix` |
| `solydxk` | SolydXK | `SolydX`, `SolydK`, `Solyd` |
| `whonix` | Whonix | `Whonix` |
| `tsurugi` | Tsurugi | `Tsurugi` |
| `caine` | CAINE | `CAINE` |
| `deft` | DEFT | `DEFT-` |
| `dragonos` | DragonOS | `DragonOS` |
| `makulu` | MakuluLinux | `Makulu` |
| `lxle` | LXLE | `LXLE` |
| `septor` | Septor | `Septor` |
| `linuxfx` | Linuxfx | `Linuxfx` |
| `armbian` | Armbian | `Armbian` |
| `mobian` | Mobian | `Mobian` |
| `postmarketos` | postmarketOS | `postmarketOS` |
| `hamonikr` | HamoniKR | `HamoniKR` |
| `univention` | Univention | `Univention`, `UCS-` |
| `zentyal` | Zentyal | `Zentyal` |
| `vyos` | VyOS | `VyOS` |
| `volumio` | Volumio | `Volumio` |
| `dietpi` | DietPi | `DietPi` |
| `homeassistant` | Home Assistant OS | `haos`, `Home-Assistant` |
| `openwrt` | OpenWrt | `OpenWrt` |
| `libreelec` | LibreELEC | `LibreELEC` |
| `osmc` | OSMC | `OSMC` |
| `coreelec` | CoreELEC | `CoreELEC` |
| `moode` | moOde | `moOde` |
| `emuelec` | EmuELEC | `EmuELEC` |
| `rocknix` | ROCKNIX | `ROCKNIX`, `JELOS` |
| `avlinux` | AV Linux | `AVLinux` |
| `openkylin` | openKylin | `openKylin` |
| `uos` | UOS | `UOS-`, `Uniontech` |
| `boot-repair` | Boot-Repair-Disk | `Boot-Repair` |
| `wifislax` | Wifislax | `Wifislax` |
| `webconverger` | Webconverger | `Webconverger` |
| `linspire` | Linspire | `Linspire` |
| `astra` | Astra Linux | `Astra-Linux` |
| `debian` | Debian | `Debian` |
| `omarchy` | Omarchy | `Omarchy` |
| `blackarch` | BlackArch | `BlackArch` |
| `endeavouros` | EndeavourOS | `EndeavourOS`, `Endeavour` |
| `manjaro` | Manjaro | `Manjaro` |
| `cachyos` | CachyOS | `CachyOS`, `Cachy` |
| `garuda` | Garuda Linux | `Garuda` |
| `archcraft` | Archcraft | `Archcraft` |
| `archbang` | ArchBang | `ArchBang` |
| `archlabs` | ArchLabs | `ArchLabs` |
| `bluestar` | Bluestar | `Bluestar` |
| `parabola` | Parabola | `Parabola` |
| `hyperbola` | Hyperbola | `Hyperbola` |
| `biglinux` | BigLinux | `BigLinux` |
| `mabox` | Mabox | `Mabox` |
| `archman` | Archman | `Archman` |
| `xerolinux` | XeroLinux | `XeroLinux`, `Xero` |
| `chakra` | Chakra | `Chakra` |
| `instantos` | instantOS | `instantOS` |
| `obarun` | Obarun | `Obarun` |
| `namib` | Namib | `Namib` |
| `ctlos` | Ctlos | `Ctlos` |
| `archex` | ArchEx | `ArchEx` |
| `blendos-arch` | Bigocean | `BigOcean` |
| `hyprarch` | Hyprarch | `Hyprarch` |
| `rebornos-fenix` | RebornOS Fenix | `Fenix` |
| `crystal-arch` | Crystal Linux | `Crystal-Linux` |
| `archbox` | ArchBox | `ArchBox` |
| `arkane` | Arkane Linux | `Arkane` |
| `ataraxia` | Ataraxia Linux | `Ataraxia` |
| `arch` | Arch Linux | `archlinux`, `Arch` |
| `opensuse-aeon` | openSUSE Aeon | `Aeon` |
| `opensuse-kalpa` | openSUSE Kalpa | `Kalpa` |
| `opensuse-microos` | openSUSE MicroOS | `MicroOS` |
| `opensuse-leap-micro` | openSUSE Leap Micro | `Leap-Micro` |
| `opensuse-slowroll` | openSUSE Slowroll | `Slowroll` |
| `suse-sles` | SUSE Linux Enterprise | `SLES`, `SLED`, `SUSE-Linux` |
| `opensuse-tumbleweed` | openSUSE Tumbleweed | `openSUSE-Tumbleweed`, `Tumbleweed` |
| `opensuse-leap` | openSUSE Leap | `openSUSE-Leap`, `Leap-` |
| `opensuse` | openSUSE | `openSUSE` |
| `tencentos` | TencentOS | `TencentOS` |
| `centos-stream` | CentOS Stream | `CentOS-Stream` |
| `centos` | CentOS | `CentOS` |
| `scientific` | Scientific Linux | `Scientific` |
| `amazon-linux` | Amazon Linux | `Amazon-Linux`, `al2023` |
| `openeuler` | openEuler | `openEuler`, `EulerOS` |
| `anolis` | Anolis OS | `Anolis`, `OpenAnolis` |
| `eurolinux` | EuroLinux | `EuroLinux` |
| `rosa` | ROSA Linux | `ROSA`, `Rosa-Linux` |
| `altlinux` | ALT Linux | `ALT-Linux`, `alt-workstation`, `alt-p`, `alt-kworkstation` |
| `photon` | VMware Photon OS | `Photon` |
| `azure-linux` | Azure Linux | `Azure-Linux`, `CBL-Mariner`, `Mariner` |
| `navy` | NavyLinux | `NavyLinux` |
| `clearos` | ClearOS | `ClearOS` |
| `nethserver` | NethServer | `NethServer` |
| `rockstor` | Rockstor | `Rockstor` |
| `ipfire` | IPFire | `IPFire` |
| `springdale` | Springdale Linux | `Springdale` |
| `redos` | RED OS | `RED-OS` |
| `almalinux-kitten` | AlmaLinux Kitten | `Kitten` |
| `vzlinux` | VzLinux | `VzLinux` |
| `alma` | AlmaLinux | `AlmaLinux`, `Alma` |
| `rocky` | Rocky Linux | `Rocky` |
| `oracle-linux` | Oracle Linux | `OracleLinux` |
| `rhel` | Red Hat Enterprise Linux | `rhel`, `Red Hat` |
| `gentoo` | Gentoo | `Gentoo`, `install-amd64-minimal`, `livegui-amd64` |
| `void` | Void Linux | `void-`, `voidlinux` |
| `solus` | Solus | `Solus` |
| `clear-linux` | Clear Linux | `clear-linux`, `clear-` |
| `nixos` | NixOS | `nixos` |
| `penguin` | Penguins (penguins-eggs) | `Penguin`, `egg-of` |
| `cutefish` | Cutefish OS | `Cutefish`, `CutefishOS` |
| `lordos` | LordOS | `LordOS` |
| `peppermint` | Peppermint OS | `Peppermint` |
| `q4os` | Q4OS | `Q4OS` |
| `bodhi` | Bodhi Linux | `Bodhi` |
| `antix` | antiX | `antiX` |
| `sparky` | SparkyLinux | `Sparky` |
| `devuan` | Devuan | `Devuan` |
| `kodachi` | Kodachi | `Kodachi` |
| `pureos` | PureOS | `PureOS` |
| `trisquel` | Trisquel | `Trisquel` |
| `raspberrypi-os` | Raspberry Pi OS | `raspios`, `Raspberry`, `RaspberryPi`, `Raspbian` |
| `nitrux` | Nitrux | `Nitrux` |
| `linux-lite` | Linux Lite | `LinuxLite` |
| `vanilla` | Vanilla OS | `Vanilla` |
| `chimera-linux` | Chimera Linux | `Chimera-Linux` |
| `chimeraos` | ChimeraOS | `ChimeraOS`, `Chimera` |
| `artix` | Artix Linux | `Artix` |
| `arcolinux` | ArcoLinux | `ArcoLinux`, `Arco` |
| `pclinuxos` | PCLinuxOS | `PCLinuxOS`, `PCLOS` |
| `mageia` | Mageia | `Mageia` |
| `openmandriva` | OpenMandriva | `OpenMandriva`, `ROME-`, `Mandriva` |
| `slackware` | Slackware | `Slackware` |
| `slax` | Slax | `Slax` |
| `alpine` | Alpine Linux | `alpine` |
| `tinycore` | Tiny Core | `TinyCore`, `CorePlus`, `CorePure` |
| `puppy` | Puppy Linux | `Puppy`, `FossaPup`, `BookwormPup`, `TrixiePup`, `S15Pup` |
| `tails` | Tails | `tails-` |
| `qubes` | Qubes OS | `Qubes` |
| `rebornos` | RebornOS | `RebornOS`, `Reborn` |
| `athenaos` | Athena OS | `Athena` |
| `crystal` | Crystal Linux | `Crystal` |
| `pentoo` | Pentoo | `Pentoo` |
| `backbox` | BackBox | `BackBox` |
| `kaisen` | Kaisen Linux | `Kaisen` |
| `elive` | Elive | `Elive` |
| `gnome-os` | GNOME OS | `gnome_os`, `gnome_nightly` |
| `pardus` | Pardus | `Pardus` |
| `feren` | Feren OS | `Feren` |
| `voyager` | Voyager Linux | `Voyager` |
| `regata` | Regata OS | `Regata` |
| `salix` | Salix | `Salix` |
| `zenwalk` | Zenwalk | `Zenwalk` |
| `emmabuntus` | Emmabuntus | `Emmabuntus` |
| `holoiso` | HoloISO | `HoloISO` |
| `batocera` | Batocera | `Batocera` |
| `recalbox` | Recalbox | `Recalbox` |
| `retropie` | RetroPie | `RetroPie` |
| `lakka` | Lakka | `Lakka` |
| `guix` | GNU Guix | `Guix` |
| `slackel` | Slackel | `Slackel` |
| `absolute` | Absolute Linux | `Absolute` |
| `porteus` | Porteus | `Porteus` |
| `crux` | CRUX | `CRUX` |
| `dragora` | Dragora | `Dragora` |
| `gobolinux` | GoboLinux | `GoboLinux`, `Gobo` |
| `kaos` | KaOS | `KaOS-` |
| `lfs` | Linux From Scratch | `LFS`, `Linux-From-Scratch` |
| `bedrock` | Bedrock Linux | `Bedrock` |
| `damnsmall` | Damn Small Linux | `DSL-`, `Damn-Small` |
| `slitaz` | SliTaz | `SliTaz` |
| `sabayon` | Sabayon | `Sabayon` |
| `calculate` | Calculate Linux | `Calculate`, `CLD-`, `CLDX` |
| `redcore` | Redcore | `Redcore` |
| `funtoo` | Funtoo | `Funtoo` |
| `nutyx` | NuTyX | `NuTyX` |
| `adelie` | Adelie Linux | `Adelie`, `Adélie` |
| `venom` | Venom Linux | `Venom` |
| `exton` | ExTiX | `ExTiX`, `Exton` |
| `blackpanther` | Black Panther OS | `BlackPanther` |
| `blacklab` | Black Lab Linux | `BlackLab` |
| `drauger` | Drauger OS | `Drauger` |
| `endless` | Endless OS | `Endless`, `eos-` |
| `murena` | Murena /e/OS | `Murena`, `e-os` |
| `rlxos` | rlxos | `rlxos` |
| `iodeos` | iodeOS | `iodeOS` |
| `kde-linux` | KDE Linux | `KDE-Linux` |
| `aerynos` | AerynOS | `AerynOS`, `Serpent-OS` |
| `particleos` | ParticleOS | `ParticleOS` |
| `talos` | Talos Linux | `Talos` |
| `flatcar` | Flatcar | `Flatcar` |
| `kairos` | Kairos | `Kairos` |
| `bottlerocket` | Bottlerocket | `Bottlerocket` |
| `rancheros` | RancherOS | `RancherOS`, `k3os` |
| `harvester` | Harvester | `Harvester` |
| `ovirt` | oVirt | `oVirt` |
| `smartos` | SmartOS | `SmartOS` |
| `zimaos` | ZimaOS | `ZimaOS` |
| `casaos` | CasaOS | `CasaOS` |
| `yunohost` | YunoHost | `YunoHost` |
| `umbrel` | umbrelOS | `umbrelOS`, `Umbrel` |
| `knopper-cloud` | Cloud Linux | `CloudLinux` |
| `pearl` | Pearl Linux | `Pearl` |
| `zephix` | Zephix | `Zephix` |
| `tribblix` | Tribblix | `Tribblix` |
| `linux-generic` | Linux (generic) | `Linux` |

### Windows

| Class (icon file) | System | Filename contains |
|---|---|---|
| `revios` | ReviOS | `ReviOS`, `Revision OS` |
| `tiny11` | Tiny11 | `Tiny11` |
| `tiny10` | Tiny10 | `Tiny10` |
| `atlasos` | AtlasOS | `AtlasOS` |
| `ghostspectre` | Ghost Spectre | `Ghost Spectre`, `Spectre` |
| `xlite` | Windows X-Lite | `X-Lite` |
| `windows-server` | Windows Server | `Windows Server`, `Server2016`, `Server2019`, `Server2022`, `Server2025` |
| `windows-xp` | Windows XP | `Windows XP`, `WinXP`, `en_windows_xp` |
| `windows-vista` | Windows Vista | `Windows Vista`, `Vista` |
| `windows-2000` | Windows 2000 | `Windows 2000`, `Win2000`, `Win2k` |
| `windows-98` | Windows 98 | `Windows 98`, `Win98` |
| `winpe` | Windows PE | `WinPE`, `Win10PE`, `Win11PE`, `WinPE10`, `Strelec` |
| `windows-10-iot` | Windows IoT | `IoT-Enterprise`, `Windows-IoT`, `Win10IoT` |
| `windows11` | Windows 11 | `Windows 11`, `Win11` |
| `windows10` | Windows 10 | `Windows 10`, `Win10` |
| `windows8` | Windows 8 / 8.1 | `Windows 8`, `Win8` |
| `windows7` | Windows 7 | `Windows 7`, `Win7` |
| `windows` | Windows (other) | `Windows`, `Server_EVAL` |

### Utilities

| Class (icon file) | System | Filename contains |
|---|---|---|
| `drparted` | Dr.Parted | `Dr.Parted`, `Dr Parted` |
| `gparted` | GParted | `GParted` |
| `partitionwizard` | MiniTool Partition Wizard | `MT Partition`, `Partition Wizard`, `MiniTool`, `pwhe`, `pwfree` |
| `clonezilla` | Clonezilla | `Clonezilla` |
| `systemrescue` | SystemRescue | `System Rescue`, `sysrescue` |
| `hirensbootcd` | Hiren's BootCD | `HBCD`, `Hiren` |
| `memtest` | Memtest | `MemTest`, `mt86` |
| `rescatux` | Rescatux | `Rescatux` |
| `supergrubdisk` | Super GRUB2 Disk | `SuperGrub`, `sgd_` |
| `rescuezilla` | Rescuezilla | `Rescuezilla`, `RedoRescue` |
| `shredos` | ShredOS | `ShredOS` |
| `dban` | DBAN | `DBAN` |
| `ubcd` | Ultimate Boot CD | `UBCD` |
| `partedmagic` | Parted Magic | `PartedMagic`, `pmagic` |
| `netbootxyz` | netboot.xyz | `netboot` |
| `medicat` | Medicat | `Medicat` |
| `aomei` | AOMEI | `AOMEI` |
| `acronis` | Acronis | `Acronis` |
| `macrium` | Macrium Reflect | `Macrium` |
| `konboot` | Kon-Boot | `Kon-Boot` |
| `ophcrack` | Ophcrack | `Ophcrack` |
| `bootrepair` | Boot Repair | `BootRepair`, `Boot-Repair-Disk` |
| `lazesoft` | Lazesoft | `Lazesoft` |
| `paragon` | Paragon | `Paragon` |
| `trk` | Trinity Rescue Kit | `Trinity`, `TRK` |
| `ntpasswd` | Offline NT Password | `ntpasswd`, `NT-Password`, `Offline-NT` |
| `veeam` | Veeam Recovery | `Veeam` |
| `bitdefender` | Bitdefender Rescue | `Bitdefender` |
| `kaspersky` | Kaspersky Rescue | `Kaspersky` |
| `eset` | ESET SysRescue | `ESET` |
| `drweb` | Dr.Web LiveDisk | `Dr.Web`, `DrWeb`, `LiveDisk` |
| `spinrite` | SpinRite | `SpinRite` |
| `ipxe` | iPXE | `iPXE` |
| `refind` | rEFInd | `rEFInd` |
| `victoria` | Victoria HDD | `Victoria` |
| `hdat2` | HDAT2 | `HDAT2` |
| `mhdd` | MHDD | `MHDD` |
| `gandalf` | Gandalf Windows PE | `Gandalf` |
| `easeus` | EaseUS | `EaseUS` |
| `rescuedisk` | Rescue Disk | `RescueDisk` |
| `usbtool` | Bootable USB Tool | `Rufus`, `Etcher` |
| `clover` | Clover | `Clover` |
| `syslinux` | Syslinux | `Syslinux` |
| `systemback` | Systemback | `Systemback` |
| `aptoide` | Toolbox | `Toolbox-ISO` |
| `fog` | FOG Project | `FOGProject` |
| `ventoy` | Ventoy | `Ventoy` |

### BSD, hypervisors and other systems

| Class (icon file) | System | Filename contains |
|---|---|---|
| `freebsd` | FreeBSD | `FreeBSD` |
| `openbsd` | OpenBSD | `OpenBSD`, `install7`, `install8` |
| `netbsd` | NetBSD | `NetBSD` |
| `ghostbsd` | GhostBSD | `GhostBSD` |
| `proxmox-backup` | Proxmox Backup | `proxmox-backup` |
| `proxmox-mail` | Proxmox Mail Gateway | `proxmox-mail` |
| `proxmox` | Proxmox VE | `Proxmox` |
| `truenas` | TrueNAS | `TrueNAS`, `FreeNAS` |
| `opnsense` | OPNsense | `OPNsense` |
| `pfsense` | pfSense | `pfSense` |
| `openmediavault` | openmediavault | `openmediavault` |
| `macos` | macOS / Hackintosh | `macOS`, `Hackintosh`, `OpenCore`, `OSX`, `Sonoma` |
| `esxi` | VMware ESXi | `ESXi`, `VMware-VMvisor`, `VMvisor` |
| `xcp-ng` | XCP-ng | `XCP-ng` |
| `unraid` | Unraid | `Unraid` |
| `dragonfly` | DragonFly BSD | `DragonFly` |
| `midnightbsd` | MidnightBSD | `MidnightBSD` |
| `nomadbsd` | NomadBSD | `NomadBSD` |
| `hardenedbsd` | HardenedBSD | `HardenedBSD` |
| `xigmanas` | XigmaNAS | `XigmaNAS` |
| `hellosystem` | helloSystem | `helloSystem` |
| `furybsd` | FuryBSD | `FuryBSD` |
| `openindiana` | OpenIndiana | `OpenIndiana` |
| `omnios` | OmniOS | `OmniOS` |
| `illumos` | illumos | `illumos` |
| `solaris` | Oracle Solaris | `Solaris` |
| `minix` | MINIX | `MINIX` |
| `plan9` | Plan 9 | `plan9`, `9front` |
| `redox` | Redox OS | `Redox` |
| `serenityos` | SerenityOS | `Serenity` |
| `templeos` | TempleOS | `TempleOS` |
| `kolibrios` | KolibriOS | `Kolibri` |
| `aros` | AROS | `AROS`, `Icaros` |
| `menuetos` | MenuetOS | `Menuet` |
| `genode` | Genode | `Genode` |
| `hurd` | GNU Hurd | `Hurd` |
| `sculpt` | Sculpt OS | `Sculpt` |
| `bsd-generic` | BSD (generic) | `BSD` |
| `hyperv` | Hyper-V Server | `HyperV` |
| `vmware-vsphere` | VMware vSphere | `vSphere`, `VMware` |
| `windows-recovery` | Windows Recovery | `WinRE`, `WinRecovery` |
| `sophos` | Sophos | `Sophos` |
| `endian` | Endian | `Endian` |
| `untangle` | Untangle | `Untangle` |
| `freedos` | FreeDOS | `FreeDOS`, `FDOS` |
| `reactos` | ReactOS | `ReactOS` |
| `haiku` | Haiku | `Haiku` |
| `fydeos` | FydeOS | `FydeOS`, `Fyde` |
| `chromeos-flex` | ChromeOS Flex | `ChromeOS Flex` |
| `cloudready` | CloudReady | `CloudReady`, `Neverware` |
| `chromiumos` | Chromium OS | `ChromiumOS` |
| `brunch` | Brunch (ChromeOS) | `Brunch` |
| `chromeos` | ChromeOS | `ChromeOS` |
| `blissos` | BlissOS | `BlissOS`, `Bliss-` |
| `primeos` | PrimeOS | `PrimeOS` |
| `android-x86` | Android x86 | `Android`, `BlissOS`, `PrimeOS`, `Bliss-` |

### Fallbacks and file types

| Class (icon file) | System | Filename contains |
|---|---|---|
| `rescue` | Rescue | `Rescue`, `Recovery` |
| `utilities` | Utilities | `Utility`, `Utilities` |
| `tools` | Tools | `Tools`, `Toolkit` |
| `iso` | ISO image | file type fallback or manual |
| `img` | IMG image | file type fallback or manual |
| `wim` | WIM image | file type fallback or manual |
| `vhd` | VHD image | file type fallback or manual |
| `vhdx` | VHDX image | file type fallback or manual |
| `efi` | EFI file | file type fallback or manual |
| `unknown` | Unknown | file type fallback or manual |

## Extras

`extras/splash/` holds three 3840x2160 splash images (black, red, mono). Ventoy has no splash screen setting, so they are not part of any theme. Use them as wallpapers or documentation art.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Default Ventoy look | Check the path `/ventoy/theme/<folder>/theme.txt`. Make sure the folder is not nested twice and the file is named `ventoy.json`, not `ventoy.json.txt`. |
| `ventoy.json` ignored | It is probably invalid JSON (a missing comma is typical). Use F5, then the plugin check menu, or a JSON validator. |
| Missing or generic icons | Keys are case sensitive. Compare your file name with the tables above, then check F5, plugin check, menu class. |
| Wrong icon | An earlier key also matches. Move your entry to the top of `menu_class`. |
| Tiny or oversized text | `gfxmode`, `theme.file` and the fonts must all be the same set (1080p or 4K). |
| Plain system font | A `fonts` path is wrong. All three fonts for your resolution must be listed. |
| Black screen, garbled display or slow menu | Use the 1080p files, try `"gfxmode": "1024x768"`, or press F7 for text mode. |
| Stretched artwork | The artwork is 16:9. Other aspect ratios are stretched. |
| Folders not shown | Check that the `control` block was copied, or press F3. |
| Raw file names with .iso | The ISO path in `menu_alias` must match exactly: folder, file name and capitalisation. |
| Theme missing in Legacy BIOS only | Check that the graphics card supports the chosen mode. Try 1024x768. |

## Credits and licences

Menu and label text uses Inter (SIL Open Font License, see `fonts/INTER-LICENSE.txt` in each theme). The dot matrix font and all artwork were made for this pack.

Licences: code and configuration under the MIT License (`LICENSE`); artwork, icons and the dot matrix font under CC BY-SA 4.0 (`LICENSE-ART`).
