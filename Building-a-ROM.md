# Installation

- Install the required dependencies listed in [README.md](https://github.com/rodri042/piugba#install). Though the instructions are made for *Windows*, all the tools are available for *Linux* distributions.
- Check if everything is working correctly running `./scripts/toolchain/check.sh`

# Song library

- Create in `src/data/content/songs` one folder per song, including:
  - one `.mp3` file with the **song**
  - one `.png` file with the **background**
  - one `.ssc` file with the **charts**
- *Optionally, add a **ROM name** to `src/data/content/songs/romname.txt` and it'll appear on the start screen (maximum is 12 characters).*
- Run `make import` to create the **game's database** in `src/data/content/files.gbfs`

# Compilation

The game requires two things in order to compile:
- A folder with **compiled sprites**, located in `src/data/content/_compiled_sprites`
  * Use `make assets` to create it
- A **GBFS file** with all the songs and images, located in `src/data/content/files.gbfs`
  * Use `make import` to create it

To create and run the ROM file, execute `make restart ENV=production` or `make restart` for development.

# Adding bosses

The import script generates a list with all the songs and their assigned levels, sorted by level and [complexity](https://github.com/rodri042/piugba/wiki/Song-order#complexity-index-%CE%A9).

If you want, you can make the last song of each level a "boss fight", by using the custom `#PIUGBA` SSC tag. See the example in [SSC format](https://github.com/rodri042/piugba/wiki/SSC-format#example).

The message will be shown before the song and all the mods will be applied **only in CAMPAIGN mode**.

# Reordering songs

To reorder a song at a difficulty level, the easiest way is to use a `#PIUGBA_ORDER` SSC tag to override the song's `#METER` (level). This will keep the song's level untouched and use the new order tag when sorting.

If you don't want the importer to order the songs by level, run `make import SORT=dir` and it'll use the alphabetical order of directories. Keep in mind that doing this will create the same setlist for the three difficulty levels.

# Reassigning levels

If you don't like how the importer [assigned](https://github.com/rodri042/piugba/wiki/Autoimporting-songs#level-to-difficulty) difficulty levels to a particular song, you can set it manually:
- Play the song in the arcade mode and choose 3 levels
- Find those 3 charts in the SSC file and change their `#DIFFICULTY` SSC tag to `NORMAL`, `HARD`, or `CRAZY`

# The ROM ID

The import process generates a file in `src/data/content/songs/romid.u32`.
Next time you run `make import`, it'll reuse that file and the generated ROM will be savefile-compatible.

:warning: If you change the number of songs or its order, you must **delete it**, or the song count will be wrong.

# Fixing problems

## Correcting offsets

If a song doesn't feel right, it may be out of sync. This can happen quite enough as the MP3 format ~~[is broken](https://superuser.com/questions/400790/how-to-convert-wav-to-mp3-without-adding-silence-at-the-beginning)~~ can't guarantee a consistent silence duration at the beginning. Songs are converted into GSM format with a different decoder, so even if a song works well on *StepMania*, it can be one or two frames out on *piuGBA*.

To fix that, you can calculate a new offset in-game when running in **development mode**.
- Use `B+START` and `B+SELECT` to apply -8ms and +8ms offsets (which will make arrows appear later and earlier, respectively)
  * The current offset will appear as a fixed combo value (a red number means negative)
- When you finish the song, remember the final offset in the combo value
- Go to the song's file, look for the `#OFFSET` SSC tag, and add the offset you calculated (divided by 1000, so it's in seconds) to the current value. It will appear multiple times, one per chart. Only modify the chart you played
  * For example, if you corrected an s17 chart and ended up with a red combo value of 32: find the chart that says `#METER:17`, and look at its `#OFFSET`. If it has `#OFFSET:-0.145500`, you must set `-0.145500 + (-32/1000)` as the new offset ⇒ `#OFFSET:-0.177500`
- Save and run `make reimport` to import the song library again without recompiling

## Correcting backgrounds

Background images are automatically scaled to **240x160** and reduced to **254 colors**. To do it manually, use a **.bmp image** instead of a .png, and the importer will bypass all resolution and color conversions and go straight to the encoding part.

:warning: Always test the songs with the **FULL_DARK** background mode. Since the GBA can only blend non-transparent colors (that means, index > 0), you'll want to have a dark (or unused) color on index 0:
- Open the image in **GIMP**
- Image -> Mode -> **Indexed**...
  * Generate optimum palette of **254 colors**
- Image -> **Scale Image**...
  * Scale to **240x160**
- Color -> Map -> **Rearrange Colormap**...
  * Move a **dark color** to **index 0**
- Export as **BMP**