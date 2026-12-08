# Touch Sister (おさわり修道女) Var1.05 — English patch (BepInEx variant)

This branch tracks the BepInEx part of the English patch for game version **Var1.05**:

- `BepInEx/` + `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`: BepInEx 5.4.23.3
- `BepInEx/plugins/TochSisterEN/`: plugin that translates the text compiled into the game code at startup
  (`code_strings.tsv`); `Assembly-CSharp.dll` stays original

The translated Unity scene files (`TochSister_Data/level0` … `level13`, `TochSister_Data/sharedassets0.assets`:
scene text, help/status texts, label layout and the English title logo) are not stored in Git. They ship only in the
full release package `TochSister_Var1.05_EN_BepInEx.zip`, whose `manifest.json` lists every file with its hash.

## Install

Extract the full release package over a Var1.05 game folder (the one containing `TochSister.exe`), overwriting
existing files. Back up `TochSister_Data/level*` and `TochSister_Data/sharedassets0.assets` first if you want to revert.
Copying only the files of this branch translates the code text but leaves the scenes in Japanese.
The Var1.00 patch does not fit Var1.05 (and this one does not fit Var1.00).

Plugin switch: `BepInEx/config/dazedtl.tochsister.english.cfg` (`Enabled = true/false`).

## Uninstall

Restore the backed-up files, then delete `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version` and `BepInEx/`.

## Notes

- Saves (`TochSister_Data/data_*.json`) are not touched.
- Dialogue keeps the original font size; long menu labels shrink slightly (never below 60 %) to fit.
- The player name field accepts up to 7 characters.
- Fixes the "Simple Touch Mode" checkbox in the Options window of the Home and Recollections screens, which still
  has no click target in the original Var1.05 (Var1.05 itself fixed the other Options buttons there).
- The `original` branch follows the same file scope; the untranslated Unity files are kept outside Git.
