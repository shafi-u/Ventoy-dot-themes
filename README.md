# Ventoy Dot

Five standalone themes for [Ventoy](https://www.ventoy.net). Black OLED look, dot matrix type, thin line work and one red accent. Each theme comes with 397 original icons for operating systems and tools, folder view, and menu names

A fan-made design inspired by Nothing, Teenage Engineering and Braun. Not affiliated with or endorsed by Nothing Technology, Ventoy, Microsoft or any Linux distribution.

| | |
|---|---|
| ![Glyph Core](ventoy-dot-glyph-core/preview.png)<br>**Glyph Core** | ![Engineering Blueprint](ventoy-dot-blueprint/preview.png)<br>**Engineering Blueprint** |
| ![Boot Sequence](ventoy-dot-boot-sequence/preview.png)<br>**Boot Sequence** | ![Minimal OLED](ventoy-dot-minimal-oled/preview.png)<br>**Minimal OLED** |
| ![Menu](ventoy-dot-menu/preview.png)<br>**Menu** | ![Folders](extras/00_folders.png)<br>**Folders** |
| | |
## Download

Clone the repo or use Code, Download ZIP on GitHub, then copy one theme folder.

## Install

**Recommended:** use [VentoyThemer 1.1.0](https://github.com/ErrorGone-YT/VentoyThemer/releases/tag/v1.1.0) (Windows and Linux builds), a free tool that installs, switches and removes Ventoy themes and manages `ventoy.json` for you. Add a theme folder or ZIP from this repo in the app. For the clean names and folder view, still use the theme's `ventoy.json` as described in steps 2 and 3 below.

**Manual install:**

1. Copy one theme folder, for example `ventoy-dot-glyph-core`, to `/ventoy/theme/` on the Ventoy data partition.
2. Create the folders `Linux`, `Windows`, `Utilities` and `Other` at the top of the partition and put your ISOs in them.
3. Copy the theme's `ventoy.json` to `/ventoy/ventoy.json`. On a 4K screen use `ventoy_4k.json` instead, renamed to `ventoy.json`.
4. Boot from the drive.

If you already have a `ventoy.json`, merge the `control`, `theme`, `menu_alias` and `menu_class` blocks into it.

```
Ventoy data partition
├── ventoy/
│   ├── ventoy.json
│   └── theme/ventoy-dot-glyph-core/
├── Linux/
├── Windows/
├── Utilities/
└── Other/
```
## Clean names

Ventoy cannot hide file extensions globally, so each image needs an exact-path entry in `menu_alias`. The included `ventoy.json` already has one for a conventional file name per system, for example `/Linux/Fedora Silverblue.iso` shows as "Fedora Silverblue".

For other file names, run the scanner. It finds every ISO, IMG, WIM, VHD, VHDX and EFI file and writes the entries for you. It is in every theme folder (Python 3, no dependencies):

```
python3 ventoy_alias_scan.py E:\                 # preview only
python3 ventoy_alias_scan.py E:\ --write         # merge into ventoy.json, keeps a .bak copy
python3 ventoy_alias_scan.py E:\ --label "My-File.iso=Custom name"
```

## Icons

397 original icons for operating systems and tools.

| | |
|---|---|
| ![Icon Set 1](extras/icon_set1.png)<br>**Icon Set 1** | ![Icon Set 2](extras/icon_set2.png)<br>**Icon Set 2** |
| | |

`menu_class` matches part of the file name (case sensitive, first match wins) and picks an icon:

```json
{ "key": "Ubuntu", "class": "ubuntu" }
```

Specific names come before general ones, so `Fedora-Silverblue` gets the Silverblue icon, not Fedora. Files with no match use Ventoy's built-in classes (`vtoyiso`, `vtoyimg`, `vtoywim`, `vtoyefi`, `vtoyvhd`). To add your own, put a 256x256 PNG in `icons/` and add a rule near the top of `menu_class`.

The full icon sheet is in `extras/icon_set.png`.

## Supported systems (397 icons)

<details>
<summary>Linux</summary>

Ultramarine GNOME, Ultramarine KDE Plasma, Ultramarine, Nobara, Bazzite DX, Bazzite, Fedora Silverblue, Fedora Kinoite, Fedora Sway Atomic, Fedora Budgie Atomic, Bluefin, Aurora, Universal Blue, Fedora CoreOS, Fedora IoT, Fedora Asahi Remix, Fedora Server, secureblue, wayblue, COSMIC Atomic, RakuOS, Anatase, bootc image, Fedora, Ubuntu Touch, Ubuntu Sway, Ubuntu Lomiri, Ubuntu Core, Ubuntu DDE, Ubuntu Server, Ubuntu Pro, Ubuntu Budgie, Ubuntu Studio, Ubuntu Kylin, Edubuntu, Ubuntu MATE, Ubuntu Unity, Ubuntu Cinnamon, Kubuntu, Xubuntu, Lubuntu, Rhino Linux, AnduinOS, TUXEDO OS, Pop!_OS, KDE neon, Zorin OS, elementary OS, LMDE, Linux Mint, Ubuntu, MX Linux, SpiralLinux, deepin, Kali Linux, Parrot OS, SteamOS, blendOS, siduction, BunsenLabs, Netrunner, Knoppix, Grml, Finnix, SolydXK, Whonix, Tsurugi, CAINE, DEFT, DragonOS, MakuluLinux, LXLE, Septor, Linuxfx, Armbian, Mobian, postmarketOS, HamoniKR, Univention, Zentyal, VyOS, Volumio, DietPi, Home Assistant OS, OpenWrt, LibreELEC, OSMC, CoreELEC, moOde, EmuELEC, ROCKNIX, AV Linux, openKylin, UOS, Boot-Repair-Disk, Wifislax, Webconverger, Linspire, Astra Linux, Debian, Omarchy, BlackArch, EndeavourOS, Manjaro, CachyOS, Garuda Linux, Archcraft, ArchBang, ArchLabs, Bluestar, Parabola, Hyperbola, BigLinux, Mabox, Archman, XeroLinux, Chakra, instantOS, Obarun, Namib, Ctlos, ArchEx, Bigocean, Hyprarch, RebornOS Fenix, Crystal Linux, ArchBox, Arkane Linux, Ataraxia Linux, Arch Linux, openSUSE Aeon, openSUSE Kalpa, openSUSE MicroOS, openSUSE Leap Micro, openSUSE Slowroll, SUSE Linux Enterprise, openSUSE Tumbleweed, openSUSE Leap, openSUSE, TencentOS, CentOS Stream, CentOS, Scientific Linux, Amazon Linux, openEuler, Anolis OS, EuroLinux, ROSA Linux, ALT Linux, VMware Photon OS, Azure Linux, NavyLinux, ClearOS, NethServer, Rockstor, IPFire, Springdale Linux, RED OS, AlmaLinux Kitten, VzLinux, AlmaLinux, Rocky Linux, Oracle Linux, Red Hat Enterprise Linux, Gentoo, Void Linux, Solus, Clear Linux, NixOS, Penguins (penguins-eggs), Cutefish OS, LordOS, Peppermint OS, Q4OS, Bodhi Linux, antiX, SparkyLinux, Devuan, Kodachi, PureOS, Trisquel, Raspberry Pi OS, Nitrux, Linux Lite, Vanilla OS, Chimera Linux, ChimeraOS, Artix Linux, ArcoLinux, PCLinuxOS, Mageia, OpenMandriva, Slackware, Slax, Alpine Linux, Tiny Core, Puppy Linux, Tails, Qubes OS, RebornOS, Athena OS, Crystal Linux, Pentoo, BackBox, Kaisen Linux, Elive, GNOME OS, Pardus, Feren OS, Voyager Linux, Regata OS, Salix, Zenwalk, Emmabuntus, HoloISO, Batocera, Recalbox, RetroPie, Lakka, GNU Guix, Slackel, Absolute Linux, Porteus, CRUX, Dragora, GoboLinux, KaOS, Linux From Scratch, Bedrock Linux, Damn Small Linux, SliTaz, Sabayon, Calculate Linux, Redcore, Funtoo, NuTyX, Adelie Linux, Venom Linux, ExTiX, Black Panther OS, Black Lab Linux, Drauger OS, Endless OS, Murena /e/OS, rlxos, iodeOS, KDE Linux, AerynOS, ParticleOS, Talos Linux, Flatcar, Kairos, Bottlerocket, RancherOS, Harvester, oVirt, SmartOS, ZimaOS, CasaOS, YunoHost, umbrelOS, Cloud Linux, Pearl Linux, Zephix, Tribblix

</details>

<details>
<summary>Windows</summary>

ReviOS, Tiny11, Tiny10, AtlasOS, Ghost Spectre, Windows X-Lite, Windows Server, Windows XP, Windows Vista, Windows 2000, Windows 98, Windows PE, Windows IoT, Windows 11, Windows 10, Windows 8 / 8.1, Windows 7, Windows (other)

</details>

<details>
<summary>Utilities</summary>

Dr.Parted, GParted, MiniTool Partition Wizard, Clonezilla, SystemRescue, Hiren's BootCD, Memtest, Rescatux, Super GRUB2 Disk, Rescuezilla, ShredOS, DBAN, Ultimate Boot CD, Parted Magic, netboot.xyz, Medicat, AOMEI, Acronis, Macrium Reflect, Kon-Boot, Ophcrack, Boot Repair, Lazesoft, Paragon, Trinity Rescue Kit, Offline NT Password, Veeam Recovery, Bitdefender Rescue, Kaspersky Rescue, ESET SysRescue, Dr.Web LiveDisk, SpinRite, iPXE, rEFInd, Victoria HDD, HDAT2, MHDD, Gandalf Windows PE, EaseUS, Rescue Disk, Bootable USB Tool, Clover, Syslinux, Systemback, Toolbox, FOG Project, Ventoy

</details>

<details>
<summary>BSD, hypervisors and other systems</summary>

FreeBSD, OpenBSD, NetBSD, GhostBSD, Proxmox Backup, Proxmox Mail Gateway, Proxmox VE, TrueNAS, OPNsense, pfSense, openmediavault, macOS / Hackintosh, VMware ESXi, XCP-ng, Unraid, DragonFly BSD, MidnightBSD, NomadBSD, HardenedBSD, XigmaNAS, helloSystem, FuryBSD, OpenIndiana, OmniOS, illumos, Oracle Solaris, MINIX, Plan 9, Redox OS, SerenityOS, TempleOS, KolibriOS, AROS, MenuetOS, Genode, GNU Hurd, Sculpt OS, BSD (generic), Hyper-V Server, VMware vSphere, Windows Recovery, Sophos, Endian, Untangle, FreeDOS, ReactOS, Haiku, FydeOS, ChromeOS Flex, CloudReady, Chromium OS, Brunch (ChromeOS), ChromeOS, BlissOS, PrimeOS, Android x86

</details>

Fallback icons: ISO, IMG, WIM, VHD, VHDX, EFI, Tools, Utilities, Rescue, Unknown. The full file name rules are in each theme's `ventoy.json`.

## Troubleshooting

| Problem | Fix |
|---|---|
| Default Ventoy look | Check that `/ventoy/theme/<folder>/theme.txt` exists and that the path in `ventoy.json` matches. |
| Wrong text size | Use `ventoy.json` for 1080p and `ventoy_4k.json` for 4K. |
| Full file names with `.iso` | The path in `menu_alias` must match exactly, including capitalisation. Run the scanner. |
| Wrong icon | Put a more specific rule above the general one in `menu_class`. |
| Files show instead of folders at the start | Folder view needs `"VTOY_DEFAULT_MENU_MODE": "1"` in `control`, which the included `ventoy.json` has. Check that the active `/ventoy/ventoy.json` still contains it (some tools overwrite the file), and that no ISOs sit in the top level of the partition. Press F3 in the Ventoy menu to switch between tree and list view. |
| Stretched background | The artwork is 16:9. |

## Credits and licences

Code and configuration: MIT (`LICENSE`). Artwork, icons and the dot matrix font: CC BY-SA 4.0 (`LICENSE-ART`). Menu text uses Inter under the SIL Open Font License (`fonts/INTER-LICENSE.txt` in each theme).
