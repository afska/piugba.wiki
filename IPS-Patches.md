> These are experimental things! Make sure you know what you are doing!

- All releases contain a `piugba.patches.zip` file with IPS patches that adapt the game for certain devices/scenarios.
- **Never combine different patches!**

## Patch list

- `patch_ed_ps2hqmode`: Enables the use of **PS/2 input** and **HQ mode** at the same time in *EverDrive* cartridges.
  * Performance of *Background videos* might be worse depending on hardware/settings. *Background videos* will be temporarily disabled during *Multiplayer mode* or *Training mode*. *HQ mode* will be disabled for all other carts.
- `patch_ezf3i1_rumble`: Enables **Rumble** in the *EZ Flash 3in1* cartridge.
- `patch_ezfo_hqmode` **(\*)**: Makes **HQ mode** work in the regular *EZ Flash Omega* (not the *Definitive Edition*).
- `patch_flash_saves` **(\*)**: Makes **flash saves** work in cartridges that use *FLASH512* instead of *SRAM/FRAM*.
- `patch_ioblink_custom`: Makes **I/O SD Blink** toggle the SD, SO, and SC pins.
- `patch_rom_fastest`: Sets the ROM speed to its **fastest setting**.
  * Only works on flash carts that support *2,1 ROM waitstates*.
- `patch_supercard`: Makes **the game** work in a *Supercard* cartridge.
  * To save, perform a quick power cycle, go to the _SAVER_ tab, select the `.sav`, press A twice to confirm.

**(\*)** Requires manual saving (`A+B+START+SELECT` outside a song saves the game).

## How to patch

- Get the file `piugba.patches.zip` from the [GitHub release](https://github.com/afska/piugba/releases).
  * Extract the files `patch_{PATCHNAME}.full.prod.ips` and `patch_{PATCHNAME}.arcade.prod.ips`
- Go to https://afska.github.io/RomPatcher.js
- Select the ROM you want to patch.
- Select the appropriate patch file (if it's a Campaign ROM, use the `full` variant; if not, use the `arcade` variant).
- Download the patched ROM.

If the patch was applied correctly, you'll see a label under the version number in the Admin Menu (for example: `[EZFO: HQMODE]`).