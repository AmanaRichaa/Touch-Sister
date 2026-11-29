# Touch Sister (おさわり修道女) Var1.00 — English patch (BepInEx variant)

This branch tracks the English runtime patch for game version **Var1.00**:

- `TochSister_Data/level0` … `level13`: translated scene text, help/status texts and bounded label autosize
- `TochSister_Data/sharedassets0.assets`: English title logo
- `BepInEx/` + `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`: BepInEx 5.4.23.3
- `BepInEx/plugins/TochSisterEN/`: plugin that translates the text compiled into the game code at startup
  (`code_strings.tsv`); `Assembly-CSharp.dll` stays original

## Install

Copy these files over a Var1.00 game folder (the one containing `TochSister.exe`), overwriting existing files.
Back up `TochSister_Data/level*` and `TochSister_Data/sharedassets0.assets` first if you want to revert.

Plugin switch: `BepInEx/config/dazedtl.tochsister.english.cfg` (`Enabled = true/false`).

## Uninstall

Restore the backed-up files, then delete `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version` and `BepInEx/`.

## Notes

- Saves (`TochSister_Data/data_*.json`) are not touched.
- Dialogue keeps the original font size; long menu labels shrink slightly (never below 60 %) to fit.
- The player name field accepts up to 7 characters.
- The `original` branch keeps the matching untranslated files.
