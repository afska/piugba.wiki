**piuGBA** has the following limitations:

- **Maximum on-screen arrows:**
  * 50 arrow sprites
  * 10 hold arrows per player
- **Maximum songs per ROM:** 99
- **Maximum ROM size:** 32MB
- **Numeric difficulty range:** 0~99
- **Maximum song duration (in multiplayer mode):**
  * 4.551 minutes *(2 audio chunks per frame, 15-bit value for audio sync)*
- **Unsupported SSC features:**
  * Negative timing segments (e.g. negative speed or bpm)
  * Progressive scrolls (`#SCROLLS` segments with a value != from 0 or 1)
  * Weird event types like:
    * `L` and `4` ("lift" and "roll head")
      * _These will make the importer fail and ignore the entire chart._
    * `M` and `K` ("mines" and "auto keysound")
      * _These are ignored and interpreted as `0`._
    * `{1|v|1|0}{1|v|1|0}{1|v|1|0}{1|v|1|0}1` (wtf1) -> `{note type|attribute|fake flag|reserved flag}`
      * _This is partially supported. If the fake flag is on, the note will be `F`, otherwise it'll be `{note type}`._
    * `xxYY000000` (wtf2)
      * _This will make the importer fail and ignore the entire chart._