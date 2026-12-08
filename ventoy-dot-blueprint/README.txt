Ventoy Dot V3: Engineering Blueprint
Exploded device drawing and engineering notes behind a centered panel.

Install (Ventoy only)
1. Copy this whole folder to /ventoy/theme/ on the Ventoy data partition, so that /ventoy/theme/ventoy-dot-blueprint/theme.txt exists.
2. Create the folders Linux, Windows, Utilities and Other at the top level of the data partition and put your ISOs in them. Keep the file names exactly as they are, or run ventoy_alias_scan.py (included) to give any new file a clean name.
3. Copy ventoy.json to /ventoy/ventoy.json. On a 4K screen copy ventoy_4k.json instead and name it ventoy.json.
   If you already have a ventoy.json, copy its "control", "theme", "menu_alias" and "menu_class" blocks into yours.
4. Boot from the USB drive. The menu opens in folder view and shows clean names without .iso.

A fan-made design inspired by Nothing (Nothing Phone, Nothing OS, Nothing Ear). Original artwork, made for Ventoy only. Not affiliated with or endorsed by Nothing Technology or Ventoy. Menu text uses Inter (SIL Open Font License, see fonts/INTER-LICENSE.txt).
