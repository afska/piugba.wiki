With no *speed mods*, **arrow time** equals **2 whole notes** (or 8 quarter notes). That's the time it takes for an arrow to scroll from the bottom of the screen to its receptacle.

=> BPM formula is:
```js
arrowTimeInMs = 60000 * 8 / (bpm * userMultiplier * songSpeedFactor)
```
