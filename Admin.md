# Admin Menu

To open the Admin Menu, press *START+SELECT+L+R* in the Start Screen:

![start](https://github.com/afska/piugba/assets/1631752/c55f7584-fca5-459d-8a82-e4f8e9fc3cec)

Then, you'll see something like this:

![admin](https://github.com/afska/piugba/assets/1631752/9d56fc1b-7a2f-4260-901f-c2f29930fe11)

## Navigation style

- When using **GBA** style (the default value), you'll navigate through menus like in any other GBA game (D-pad to move, A to confirm).
- If you switch to **PIU** style, you'll use a layout similar to the arcade cabinets (↙️↘️ to move, 🟨 to confirm).

## Rumble

When using a rumble-enabled flash cart, if enabled, it creates vibrations synchronized with the game's music.

## I/O SD Blink

It enables the player to connect some LEDs to the `SD` pin of the Link Cable port and synchronize them with the music.

![GBA pinout](https://user-images.githubusercontent.com/1631752/113549324-940f6700-95c7-11eb-80e2-799c383e5434.png)

For example, one cool mod is to solder two LED strips to the `SD` and `GND` pins, and put them at the sides:

<details> 
  <summary>(View pictures)</summary>
  <div>
    <img src="https://user-images.githubusercontent.com/1631752/113549788-6545c080-95c8-11eb-92c5-00adfdb43400.PNG" alt="Lights" />
    <img src="https://user-images.githubusercontent.com/1631752/113549533-fd8f7580-95c7-11eb-89f0-2c928d6b53be.png" alt="IO pins" />
    <img src="https://user-images.githubusercontent.com/1631752/113549562-0718dd80-95c8-11eb-8e63-d89d460669cd.png" alt="GBA mod" />
  </div>
</details>

## SRAM LED Blink

If your flash cart turns a LED on when the game is saving (such as the _EverDrive GBA X5_), you can make the ROM _save the game_ at the rhythm of the music to have a blinking light.

## Configuring song offsets in ARCADE modes

If a song/chart doesn't feel right or you're getting too many greats/goods instead of perfects, it may be out of sync. To fix that, you can enable **Offset editing**.

Once enabled, use *SELECT + L/R* on the Song Selection screen to adjust the chart offset, which will be recorded in the save file. In this mode, you can see which charts have different offsets, as they are labeled as 'a', 'b', etc. If the charts are labeled as '!', it means that they all have the same offset.

## Mark a song as defective in ARCADE modes

If you find a song/chart that doesn't work well, you can mark it as defective, so the next time you'll remember that you shouldn't play that chart.

To do it, hold **START** + **SELECT** right after you confirm the song (while the pixel animation is still playing). If you do it right, the game will return to the selection screen and show an X over the song's thumbnail.