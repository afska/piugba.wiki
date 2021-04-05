*All versions are savefile-compatible. Don't mix versions when using a Link Cable.*

# v1.4.0

**New features:**
- Hardware [[Integrations]]
  * Rumble
  * I/O SD Blink
  * SRAM LED Blink
- Arcade improvements:
  * Added Double charts support inside Single player mode
  * Added 'mark as deffective' option for broken charts
- Added save file reset options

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