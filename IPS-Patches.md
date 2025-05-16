- All releases contain a `piugba.patches.zip` file with IPS patches that adapt the game for certain devices/scenarios.
- To apply them, [follow this guide](https://github.com/afska/piugba/wiki/Admin#ez-flash-omega-patch) that explains how to use `patch_ezfo_hqmode`.
- **Never combine different patches!**

## Patch list

- `patch_ezf3i1_rumble`: Enables **Rumble** in the *EZ Flash 3in1* cartridge.
- `patch_ezfo_hqmode`: Makes **HQ mode** work in the regular *EZ Flash Omega* (not the *Definitive Edition*).
  * ⚠️ Needs manual saving. `A+B+START+SELECT` outside main gameplay saves the game.
- `patch_flash_saves`: Makes **flash saves** work in cartridges that need it.
  * ⚠️ Needs manual saving. `A+B+START+SELECT` outside main gameplay saves the game.
- `patch_ioblink_custom`: Makes **I/O SD Blink** toggle the SD, SO, and SC pins.
- `patch_supercard`: Makes **the game** work in a *Supercard* cartridge.
  * ⚠️ To save, perform a quick power cycle, go to the _SAVER_ tab, select the `.sav`, press A twice to confirm.