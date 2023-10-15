*All versions are savefile-compatible. Don't mix versions in multiplayer sessions.*

# v1.6.*

**Graphical improvements:**
- Added black outline to sprites
- Added bounce animation on note hit
- Added a SLOW background blink mode

**Bugfixes:**
- Decolorize mod now also mutates life bars
- Fixed arrow holders blinking one frame late
- _(v1.6.1)_ Fixed small glitch where fake taps were displaying the wrong tile

# v1.5.*

**New features:**
- [Wireless Adapter support](https://github.com/afska/piugba/wiki/Multiplayer)
- WIRELESS ADAPTER SUPPORT!!!

**Bugfixes:**
- Now multiplayer scores will always be in sync after a game (fixed Link Connection's packet loss)
- Fixed errors where individual difficulty levels could get out of sync in multiplayer sessions
- Fixed glitch when confirming a song selection while crossing a page
- Fixed admin menu key combo handling

**Bugfixes:**
- _(v1.5.1)_ Fixed random crash in wireless multiplayer sessions due to audio DMA conflicts with serial IRQs
- _(v1.5.1)_ Fixed wireless multiplayer slowdowns by moving time-critical code to IWRAM
- _(v1.5.2)_ Fixed graphical glitch when the initial multiplier is set to 6x
- _(v1.5.3)_ Fixed invalid memory read that affects SRAM LED Blink, but might cause other crashes
- _(v1.5.3)_ Fixed vsync method (changed in _v1.5.0_) for better battery life

# v1.4.0

**New features:**
- Hardware integrations
  * [Rumble](https://github.com/afska/piugba/wiki/Admin#rumble)
  * [I/O SD Blink](https://github.com/afska/piugba/wiki/Admin#io-sd-blink)
  * [SRAM LED Blink](https://github.com/afska/piugba/wiki/Admin#sram-led-blink)
- Arcade improvements:
  * Added [Double charts](https://github.com/afska/piugba/wiki/Admin#arcade-charts) support inside Single player mode
  * Added [mark as deffective](https://github.com/afska/piugba/wiki/Admin#mark-a-song-as-defective-in-arcade-modes) option for broken charts
  * Added Reduce Mod variant: MICRO
- Added save file reset options

**Impossible mode changes:**
  * Removed decolorize
  * Added reduce=micro

**Engine improvements:**
- Added fake notes support through the `{1|v|1|0}` SSC syntax

**Graphical improvements:**
- Improved screen transitions
- Now the selection screen background looks cleaner (less dithering below the lights)

**Bugfixes:**
- Fixed random crash due to invalid read after winning a song
- Fixed random crash due to a memory leak during screen transitions
- Fixed metronome. It was sometimes blinking on weak beats
- Now the random is more random
- Now "random steps" is more humanly usable, since it tries to avoid repeated notes

# v1.3.0

**New features:**
- Multiplayer modes via Link Cable
  * VS battles
	* Same chart (judge by score)
	* Different charts (judge by %)
  * Coop with double, 10-panel charts
- Arcade mode's improvements:
  * Progress record (best grades now appear on each chart)
  * Die report (with stage break is off, you can now see when did you die)
  * Now the last available song you have in Campaign is also unlocked (useful if you got stuck and need to use Training Mod)
- Training Mod
  * Change songs' playback speed
  * Fast-forward to the most difficult part
- Decolorize Mod (invert, gray, red, green, blue)
  * Alters screen colors
  
**Impossible mode changes:**
  * Added rate+1
  * Added decolorize=gray
  * Disabled REDUCE mod

**Engine improvements:**
  * Added fake taps (`F` events) support
  * Big SSC simfile support. PIUS files are now parsed partially so the game doesn't crash on songs with a lot of charts
  * Faster chart reading routines
  * If a song lags, now it just slows down the game without any weird audio glitches

**Misc. changes:**
  * New default background type: FULL DARK
  * Controls scene now shows alternative layouts. L is promoted as the upper-left arrow
  * Added back button to Calibration scene

**Build process updates:**
  * Arcade-only builds
  * Added offsets file support to automatically patch songs
  * Now prebuilt ROMs are provided in the Releases section, for an easier import process
  
**Removed mods:**
  * Extra judgement

# v1.2.0

- Added 6x multiplier
- New mods: 'Linear' Jump & Reduce. Impossible mode now uses them
- Improved library automatic scroll
- Decreased max lifebar mosaic in Pixelate mod
- Added rom name support
- Added debug menu to correct offsets
- Added songs' path parameter to importer script
- Fixes:
  * BPM Changes precision bug
  * Rhythm events now takes into account the audio lag
  * Initial rhythm events and blinking on weak beats
  * Boss channels in Arcade mode
  * Song title escaping
  * Random dots background glitch when using dark background types
  
# v1.1.0

- Individual (by difficulty level) song sorting using a complexity index:
  * Now NORMAL, HARD and CRAZY have different song lists
- Added SUDDEN_DEATH stage-break mod
- Added new Pixelate variant: LIFE_MAX
- Added keys hint message on second song
- Improved difficulty level detector

# v1.0.0

First public release.