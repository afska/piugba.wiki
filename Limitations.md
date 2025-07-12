**piuGBA** has the following limitations:

- **Maximum on-screen arrows:**
  * 78 arrow sprites
  * 10 hold arrows per player
- **Maximum combo**: 9999
  * *Beyond 9999, the game will continue to add to the score without displaying a higher combo number.*
- **Maximum songs per ROM:** 99
- **Maximum ROM size:** 32MB
- **Numeric difficulty range:** 0~99
- **Maximum song duration:**
  * Single player:
    * 60 minutes *(23 bits for event timestamps, but limited to 1 hour by the importer)*
  * Multiplayer:
    * 4 minutes and 33 seconds *(2 audio chunks per frame, 15-bit value for audio sync)*
- **Maximum # of events per chart:** 3250
- **Maximum real BPM**: 1048575 *(20-bit value)* (high-BPM warp trick doesn't count for this limit)
- **Unsupported SSC features:**
  * Negative timing segments (e.g. negative speed or BPM)
    * _Negative BPM/scroll will make the importer fail, but negative speeds are just ignored._
  * Progressive scrolls (`#SCROLLS` segments with a value != 0 or 1)
    * _These are *emulated* as regular speed changes. It doesn't have the same effect, but it works better than ignoring them._
    * _Real scroll support is outside the scope for this project, as it would be very resource-intensive for the GBA._
  * Weird event types like:
    * `L`/`4` (lift/roll head)
      * _These will make the importer fail and ignore the entire chart._
    * `M`/`K`/`S`/`V`/`H` (mines/auto keysound/sudden/vanish/hidden)
      * _These are ignored and interpreted as `0`._
    * `{1|v|1|0}{1|v|1|0}{1|v|1|0}{1|v|1|0}1` (advanced syntax) -> `{note type|appearance|fake flag|reserved flag}`
      * _This is partially supported. If the `fake flag` is `1`, the note will be `F`, otherwise it'll be `{note type}`._
    * `00{10a}0{10a}{10a}0{10a}00` / `00{207}00` (wtf)
      * _These will make the importer fail and ignore the entire chart._
- **UI limitations**:
  - The song selector doesn't remember the last chart variant. If a song has charts labeled _23a_ and _23b_ and the last played chart was _23b_, it preselects _23a_ when returning to the selection screen.