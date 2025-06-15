> These are experimental things! Make sure you know what you are doing!

- All releases contain a `piugba.patches.zip` file with IPS patches that adapt the game for certain devices/scenarios.
- To apply them, [follow this guide](https://github.com/afska/piugba/wiki/Admin#ez-flash-omega-patch) that explains how to use `patch_ezfo_hqmode`.
- **Never combine different patches!**

## Patch list

- `patch_ed_ps2hqmode`: Enables the use of **PS/2 input** and **HQ mode** at the same time in *EverDrive* cartridges.
  * Performance of *Background videos* might be worse depending on hardware/settings. *Background videos* will be temporarily disabled during *Multiplayer mode* or *Training mode*. *HQ mode* will be disabled for all other carts.
- `patch_ezf3i1_rumble`: Enables **Rumble** in the *EZ Flash 3in1* cartridge.
- `patch_ezfo_hqmode` **(\*)**: Makes **HQ mode** work in the regular *EZ Flash Omega* (not the *Definitive Edition*).
- `patch_flash_saves` **(\*)**: Makes **flash saves** work in cartridges that use *FLASH512* instead of *SRAM/FRAM*.
- `patch_ioblink_custom`: Makes **I/O SD Blink** toggle the SD, SO, and SC pins.
- `patch_rom_fastest`: Sets the ROM speed to its **fastest setting**. Use it if you experiment lag when using *Background videos*.
  * Only works on flash carts that support *2,1 ROM waitstates* (e.g. *EverDrive*, *EZ Flash Omega Definitive Edition*).
- `patch_supercard`: Makes **the game** work in a *Supercard* cartridge.
  * To save, perform a quick power cycle, go to the _SAVER_ tab, select the `.sav`, press A twice to confirm.

**(\*)** Requires manual saving (`A+B+START+SELECT` outside a song saves the game).
