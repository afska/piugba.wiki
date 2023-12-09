### Compatibility

- _New versions are compatible with old savefiles._
- _Don't mix versions in multiplayer sessions._
- _Don't mix `*.pius` files or `*.gbfs` libraries from different versions._

# v1.6.*

**Graphical improvements:**
- Added black outline to sprites
- Added bounce animation on note hit
- Added a *SLOW* background blink mode

**Bugfixes:**
- *Decolorize* mod now also mutates life bars
- Fixed arrow holders blinking one frame late
- _(v1.6.1)_ Fixed small glitch where fake taps were displaying the wrong tile

# v1.5.*

**New features:**
- [Wireless Adapter support](https://github.com/afska/piugba/wiki/Multiplayer)
- WIRELESS ADAPTER SUPPORT!!!
- Wireless
  - Adapter
    - Support

**Bugfixes:**
- Fixed *gba-link-connection*'s packet loss: now, multiplayer scores will always be in sync after a game
- Fixed errors where individual difficulty levels could get out of sync in multiplayer sessions
- Fixed glitch when confirming a song selection while crossing a page
- Fixed admin menu key combo handling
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
  * Added [Double charts](https://github.com/afska/piugba/wiki/Admin#arcade-charts) support inside *Single player* mode
  * Added a [mark as defective](https://github.com/afska/piugba/wiki/Admin#mark-a-song-as-defective-in-arcade-modes) option for broken charts
  * Added *Reduce* mod variant: *MICRO*
- Added save file reset options

**Impossible mode changes:**
  * Removed *Decolorize*
  * Added *Reduce* = *MICRO*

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
- Now *Random steps* is more humanly usable, since it tries to avoid repeated notes

# v1.3.0

**New features:**
- Multiplayer modes via Link Cable
  * VS battles
	* Same chart (judgement by score)
	* Different charts (judgement by %)
  * Coop with double, 10-panel charts
- Arcade mode's improvements:
  * Progress record (best grades now appear on each chart)
  * Death report (when 'Stage Break' is off, you can now see when you died)
  * Now the last available song you have in Campaign is also unlocked (this is useful if you got stuck and need to use the *Training* mod)
- *Training* mod
  * Change songs' playback speed
  * Fast-forward to the most difficult part
- *Decolorize* mod (invert, gray, red, green, blue)
  * Alters screen colors
  
**Impossible mode changes:**
  * Added *Rate* = *+1*
  * Added *Decolorize* = *GRAY*
  * Disabled *Reduce* mod

**Engine improvements:**
  * Added fake taps (`F` events) support
  * Big SSC simfile support. *PIUS* files are now parsed partially, so the game doesn't crash on songs with a lot of charts
  * Faster chart reading routines
  * If a song lags, now it just slows down the game, without any weird audio glitches

**Misc. changes:**
  * New default background type: *FULL DARK*
  * The Controls scene now shows alternative layouts. *L* is promoted as the upper-left arrow
  * Added a 'back' button to the Calibration scene

**Build process updates:**
  * Arcade-only builds
  * Added offsets file support to automatically patch songs
  * Now pre-built ROMs are provided in the Releases section, for an easier import process
  
**Removed mods:**
  * Extra judgement

# v1.2.0

- Added 6x multiplier
- New mods: 'Linear' *Jump* & *Reduce*. The *Impossible* mode now uses them
- Improved library's automatic scrolling
- Decreased max life bar mosaic in the *Pixelate* mod
- Added ROM name support
- Added debug menu to correct offsets
- Added songs' path parameter to importer script
- Fixes:
  * Precision bug in BPM changes
  * Rhythm events not taking into account the audio lag
  * Initial rhythm events not firing on time
  * Blinking on weak beats
  * Boss channel icons appearing in the *Arcade* mode
  * Song title escaping
  * Random dots glitch when using dark background types
  
# v1.1.0

- Individual song sorting (by difficulty level) using a complexity index:
  * Now *NORMAL*, *HARD* and *CRAZY* have different song lists
- Added *SUDDEN_DEATH* Stage Break mod
- Added new *Pixelate* variant: *LIFE_MAX*
- Added hint message on second song with key shortcuts
- Improved difficulty level detector

# v1.0.0

First public release.