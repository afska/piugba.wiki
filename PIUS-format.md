# Definition

```cpp
// PIU Steps (*.pius)

enum Channel { ORIGINAL, KPOP, WORLD };
enum DifficultyLevel { NORMAL, HARD, CRAZY, NUMERIC };
enum EventType {
  SET_FAKE,
  NOTE,
  HOLD_START,
  HOLD_END,
  SET_TEMPO,
  SET_TICKCOUNT,
  STOP,
  WARP,
};

typedef struct {
  char* title;          // 0x00 (31 bytes - including \0)
  char* artist;         // 0x1F (27 bytes - including \0)
  Channel channel;      // 0x3A (u8)
  u32 lastMillisecond;  // 0x3B (u32)
  u32 sampleStart;      // 0x3F (u32 - in ms)
  u32 sampleLength;     // 0x43 (u32 - in ms)

  u8 chartCount;  //       0x47 (u8)
  Chart* charts;  //       0x48 ("chartCount" times)
} Song;

typedef struct {
  DifficultyLevel difficulty;  // u8
  u8 level;

  u32 eventChunkSize;
  u32 eventCount;
  Event* events;  // ("eventCount" times)
} Chart;

typedef struct {
  int timestamp;  // in ms
  u8 data;
  /* {
        [bits 0-2] type (see EventType)
        [bits 3-7] data (5-bit array with the arrows)
      }
  */
  u32 param;
  u32 param2;
  u32 param3;
  // (params are not present in note-related events)
  u32 index = 0;
  bool handled = false;
} Event;
```

# Event params

Event | param | param2 | param3
--- | --- | --- | ---
`SET_FAKE` | fake enabled (1 or 0) | - | -
`SET_TEMPO` | bpm | scroll bpm | how many frames it should take
`SET_TICKCOUNT` | tick count | - | -
`STOP` | stop length in ms | judgeable (1 or 0) | -
`WARP` | warp length in ms | - | -