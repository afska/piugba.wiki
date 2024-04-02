# Admin Menu

The Admin Menu contains **advanced options** and **hardware integrations**.

To open it, press *L+R+START+SELECT* in the Start Screen:

![start](https://github.com/afska/piugba/assets/1631752/c55f7584-fca5-459d-8a82-e4f8e9fc3cec)

Then, you'll see something like this:

![admin](https://github.com/afska/piugba/assets/1631752/65e4a25a-6461-4ce0-84a8-0e5219469213)

## Navigation style

- When using **GBA** style (the default value), you'll navigate through menus like in any other GBA game (D-pad to move, A to confirm).
- If you switch to **PIU** style, you'll use a layout similar to the arcade cabinets (↙️↘️ to move, 🟨 to confirm).

## Rumble

- If you use a rumble-enabled flash cart, set to `CARTRIDGE` and the game will produce vibrations following the music's tempo.
- If not, you can set `I/O SC` mode and build a custom hardware solution for rumble. In this mode, the game will turn vibration ON and OFF by using Link Port's `SC` pin as a GPIO output (see connection diagram below).
- If you don't want rumble at all, set to `OFF`.

## I/O SD Blink

This option allows the player to connect LEDs to Link Port's `SD` pin and synchronize them with the music.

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

## Background videos

![videos](https://i.imgur.com/fGGFvAj.gif)

This function integrates the game with an **EverDrive** flash cart, so it reads background videos directly from the SD card. Here's how it works:
- If you downloaded a ROM that contains a video pack, you should have a `piuGBA_videos` folder.
  * Put the `piuGBA_videos` folder in the root of your SD card.
    * Use an SD card with at least UHS-I speed for optimal performance.
    * Make sure the file system is **FAT32**.
    * You can hide the folder so it doesn't appear in the EverDrive menu.
  * Enable **Background videos** in the Admin Menu.
- If you are the ROM creator, you put video files in a `_videos` folder inside your songs folder.
  * Each file name must match the **audio file** name (e.g. if the audio file is `101.MP3`, the video should be `101.MPG`).
  * Run `make import VIDEOENABLE=true`, which will create the `piuGBA_videos` folder with the processed files.
  * You should distribute the `piuGBA_videos` folder with your ROM.

This was tested with the following _EverDrive_ models:
- _EverDrive GBA X5_
- _EverDrive GBA Mini_

(using a 128GB SD card)

## EWRAM overclock

This pushes the GBA's external RAM to its fastest speed, which could potentially help when running more extreme charts. While not necessary for standard gameplay, this feature future-proofs the game for upcoming, more complex content.

Activating *Background videos* will also enable *EWRAM overclock*, as it's required for running videos and multiplayer code simultaneously.

*This won't cause any effect on a GB Micro. It won't crash, but it won't work either so videos may cause lag on multiplayer.*

## PS/2 input

Yes, you can connect a PS/2 keyboard to your GBA and play using it. Here's a connection diagram:

```
 ____________
|PS/2 --- GBA|
|------------|
|CLOCK -> SI |
|DATA --> SO |
|VCC ---> VCC|
|GND ---> GND|
```

- Left pad is controlled with **z, c, s, q, e**
- Right pad is controlled with numpad **1, 3, 5, 7, 9**
- In *Single* mode, any pad will work
- Start is mapped to **enter** and **numpad +**
- Select is mapped to **backspace** and **numpad -**
- Soft reset is mapped to **esc** and **supr**
- For training mode, you can use **left** to slow down, **right** to speed up, and **up** for fast-forward

> Using an external keyboard can introduce a bit of _input lag_. Make sure to calibrate the audio in the Settings menu.

## Configuring song offsets in ARCADE modes

![offsets](https://github.com/afska/piugba/assets/1631752/cb8b3c3a-da4d-45bc-b425-ed2f4ed8df0b)

If a song/chart doesn't feel right or you're getting too many greats/goods instead of perfects, it may be out of sync. To fix that, you can enable **Offset editing**.

Once enabled, use *SELECT + L/R* on the Song Selection screen to adjust the chart offset, which will be recorded in the save file. In this mode, you can see which charts have different offsets, as they are labeled as 'a', 'b', etc. If the charts are labeled as '!', it means that they all have the same offset.

## Mark a song as defective in ARCADE modes

![defective](https://github.com/afska/piugba/assets/1631752/e2376570-8668-4961-9905-894c89176996)

If you find a song/chart that doesn't work well, you can mark it as defective, so the next time you'll remember that you shouldn't play that chart.

To do it, hold **START** + **SELECT** right after you confirm the song (while the pixel animation is still playing). If you do it right, the game will return to the selection screen and show an X over the song's thumbnail.