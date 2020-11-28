**piuGBA** has the following limitations:

- **Maximum on-screen arrows:**
  * 50 arrow sprites
  * 10 hold arrows per player
- **Maximum songs per ROM:** 99
- **Maximum ROM size:** 32MB
- **Numeric difficulty range:** 0~99
- **Unsupported SSC features:**
  * Negative timing segments (e.g. negative speed or bpm)
  * Progressive scrolls (`#SCROLLS` segments with a value != from 0 or 1)
  * Non-numeric event types like:
    * `F` ("inline" fake segment)
    * `M` ("mines")
    * `{1|v|1|0}{1|v|1|0}{1|v|1|0}{1|v|1|0}1` (wtf1)
    * `xxYY000000` (wtf2)