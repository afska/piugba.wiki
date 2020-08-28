# Timing windows

Provided that a frame is `16.73322954 ms` long, these are the timing windows the game use:

- [0, 2] frames: **PERFECT**
- [2, 4] frames: **GOOD**
- [4, 6] frames: **BAD**
- [6, 8] frames: **MISS**

The windows are the same if the player presses a note before or after its time.

With the **Extra Judgement** mod, the times are:

- exact frame: **PERFECT**
- exact frame +/- 1: **GOOD**
- exact frame +/- 2: **BAD**
- exact frame +/- 3: **MISS**

# Combo

- Each note adds 1 to the current combo.
- Notes with more than one arrow (e.g. doubles) only count by 1.
- **GOOD**s doesn't add combo.
- **BAD**s and **MISS**es break combo.
- Hold notes create only **PERFECT**s or **MISS**es, one per tick.
  * The amount of ticks depends on the song part, specifically in the `TICKCOUNTS` segment.
  * There's always one tick at the arrow's head and one tick at the arrow's tail.

# Points

Base points per note:
- **PERFECT**: 1000
- **GREAT**: 500
- **GOOD**: 100
- **BAD**: -200
- **MISS**: -500

If your combo is > 50 and you got a perfect or great, add 1000.

# Dance grade

```js
percent = (
  perfects * 1.2
  + greats * 0.9
  + goods * 0.6
  - bads * 0.45
  - misses * 0.9
  - longNotes * 0.2
  + maxCombo * 0.05
) / totalNotes

if (percent >= 0.95 && good + bad + miss == 0)
  "SS"
else if (percent >= 0.95 && miss == 0)
  "S"
else if (percent >= 0.95)
  "A"
else if (percent >= 0.90)
  "B"
else if (percent >= 0.85)
  "C"
else if (percent >= 0.75)
  "D"
else
  "F"
```
