# Touch Sister (おさわり修道女) Var1.05 — English patch (BepInEx variant)

This branch is the complete English patch for game version **Var1.05**, as a BepInEx mod. It changes no game file:

- `BepInEx/` + `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`: BepInEx 5.4.23.3
- `BepInEx/plugins/TochSisterEN/`: plugin that translates the game while it runs:
  - `scene_patch.tsv`: the scene text (dialogue, menus, help and status texts), label layout fixes and the Options fix,
    applied to each scene as it loads
  - `title_b.bc3`: the English title logo
  - `code_strings.tsv`: the text compiled into the game code (`Assembly-CSharp.dll` stays original)

## Install

Copy the files of this branch into a Var1.05 game folder (the one containing `TochSister.exe`) that still has its
ORIGINAL files. The Var1.00 patch does not fit Var1.05 (and this one does not fit Var1.00).

Plugin switch: `BepInEx/config/dazedtl.tochsister.english.cfg` (`Enabled = true/false`).

## Uninstall

Delete `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version` and `BepInEx/`.

## Notes

- Saves (`TochSister_Data/data_*.json`) are not touched.
- Dialogue keeps the original font size; long menu labels shrink slightly (never below 60 %) to fit.
- The player name field accepts up to 7 characters.
- Fixes the "Simple Touch Mode" checkbox in the Options window of the Home and Recollections screens, which still
  has no click target in the original Var1.05 (Var1.05 itself fixed the other Options buttons there).
- A separate loader-free variant (translated Unity files) exists for the game's developer; it is not in this branch.
