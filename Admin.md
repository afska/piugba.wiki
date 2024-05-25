# Admin Menu

The Admin Menu contains **advanced options** and **hardware integrations**.

To open it, press *L+R+START+SELECT* in the Start Screen:

![start](https://github.com/afska/piugba/assets/1631752/c55f7584-fca5-459d-8a82-e4f8e9fc3cec)

Then, you'll see something like this:

![admin](https://github.com/afska/piugba/assets/1631752/d747df82-edc7-42e8-a4aa-e900df959740)

## Navigation style

- When using **GBA** style (the default value), you'll navigate through menus like in any other GBA game (D-pad to move, A to confirm).
- If you switch to **PIU** style, you'll use a layout similar to the arcade cabinets (↙️↘️ to move, 🟨 to confirm).

## Rumble

- If you use a **rumble-enabled flash cart**, set to `CARTRIDGE` and the game will produce vibrations following the music's tempo.
- If not, you can set `I/O SC` mode and build a **custom hardware solution** for rumble. In this mode, the game will turn vibration ON and OFF by using Link Port's `SC` pin as a GPIO output (see connection diagram below).
- If you don't want rumble at all, set to `OFF`.

## I/O SD Blink

This option allows the player to **connect LEDs to Link Port**'s `SD` pin and synchronize them with the music.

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

If your flash cart turns a LED on when the game is saving (such as the _EverDrive GBA X5_), you can make the ROM **save the game** at the rhythm of the music to have a blinking light.

## HQ (audio / video)
_(aka HQ mode)_

![hq](https://i.imgur.com/9D3H3DO.gif)

This function integrates the game with a flash cart, so it reads **high-quality audio** and **background videos** directly from the SD card.
- If you **downloaded a ROM** that contains an audio/video pack, you should have two folders.
  * Put the `piuGBA_audios` and `piuGBA_videos` folders in the **root of your SD card**.
    * Use at least a **UHS-I U3 A2 V30 card** (e.g. _SanDisk Extreme_ <img src="https://github.com/afska/piugba/assets/1631752/594cc9aa-e4e4-48a7-a0c2-01f2e5092f5c" alt="uhs3" width="16" height="14"> <img src="https://github.com/afska/piugba/assets/1631752/32216421-84ee-4edf-93ae-c31d620c0dd1" alt="a2" width="24" height="16"> <img src="https://github.com/afska/piugba/assets/1631752/889d841a-92c3-4ece-a666-fc200c91929a" alt="v30" width="32" height="16">) for optimal performance.
      * ![microSD](https://github.com/afska/piugba/assets/1631752/f543aa52-a830-4f44-9232-bf93f9021868)
    * You can **hide** the folders so they don't appear in the flash cart menu.
    * **All files are optional**: If a file is missing, the game will use a static image (in case of _background videos_) or default audio (in case of _high-quality audio_).
  * Enable **HQ (audio / video)** in the Admin Menu.
  * ⚠ _If you use an EZ Flash Omega/OmegaDE, refer to the **warning** below_.
- If you are **the ROM creator**, you put video files in a `_videos` folder inside your songs folder.
  * Each file name must match the **audio file** name (e.g. if the audio file is `101.MP3`, the video should be `101.MPG`).
  * Run `make import HQAUDIOENABLE=true VIDEOENABLE=true`, which will generate the `piuGBA_audios` and `piuGBA_videos` folders with the processed files.
  * You should distribute the generated folders with your ROM.

⚠ When using the _EZ Flash Omega/OmegaDE_ cartridge, **high-quality audio is required** if you also want to enable videos. This might seem like a contradiction, but using uncompressed audio actually helps performance, as the GBA won't have to decode GSM files which takes a large portion of the game loop.
  * This means, if you don't add the `piuGBA_audio` folder, you will see an error message when trying to load a song.

🤝 **Flash cart compatibility**:
- _EverDrive GBA Mini_: ✔️  Tested and working.
- _EverDrive GBA X5_: ✔️ Tested and working.
- _EZ Flash Omega Definitive Edition_: ✔️  Tested and working.
- _EZ Flash Omega_: ⚠️ Works, but patching is required, see below.

(everything was tested with a 128GB microSD card)

### EZ Flash Omega patch

Regular _EZ Flash Omega_ users need to patch the ROM in order to use HQ mode. If you have the _Definitive Edition_, you don't need this!

- Download the files named `piugba.ezfo.full.prod.ips` and `piugba.ezfo.arcade.prod.ips` from the [GitHub release](https://github.com/afska/piugba/releases). 
- Go to https://afska.github.io/RomPatcher.js
- Select the ROM you want to patch.
- Select the appropriate patch file (if it's a Campaign ROM, use the `full` variant; if not, use the `arcade` variant).
- Download the patched ROM.

If the patch was applied correctly, you'll see an `[EZFO]` label under the version number in the Admin Menu.
This patch sets the ROM speed a bit slower and removes automatic save backup so the cartridge doesn't crash when using HQ mode. The only two issues/consequences of this are:
- You might experience some audio popping.
- **You have to manually save the game** by soft resetting (*A+B+START+SELECT*) outside song gameplay. Soft resetting during a song will abort the song and exit to the song selection menu. Soft resetting in any other place will save (you'll see a `Saving...` message during 10 seconds) and then reset the game.

## EWRAM overclock

This pushes the GBA's external RAM to its **fastest speed**, which could potentially help when running more extreme charts. While not necessary for standard gameplay, this feature future-proofs the game for upcoming, more complex content.

Activating *HQ mode* will also enable *EWRAM overclock*, as it's required for running videos and multiplayer code simultaneously.

⚠️ This won't cause any effect on a *GB Micro* or *NDS*. It won't crash, but the overclock won't be applied either so videos might cause lag on multiplayer.

⚠️ A very small percentage of GBA SPs can crash using this setting, and thus, *HQ mode*. The conflicting motherboard seems to be `AGT-CPU-01`. Use with caution and always backup your save file.

## PS/2 input

Yes, you can connect a **PS/2 keyboard** to your GBA and play using it. Here's a connection diagram:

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
- On Training mode, you can use **left** to slow down, **right** to speed up, **up** for fast-forward, and **down** for rewind

> Using an external keyboard can introduce a bit of _input lag_. Make sure to calibrate the audio in the Settings menu.

## Rumble options

- **Total frames**: Number of frames that the motor will be ON during beats.
- **Pre-roll frames**: Number of frames that the motor will be ON, **before** the beat.
  - For example, if _Total frames_ is 8 and _Pre-roll frames_ is 3, the motor will start spinning 3 frames before the beat starts, and continue for 5 more frames to complete the cycle.
- **Idle cycle period**: Frame count for alternating low and high motor activity when off-beat, set to prevent cold starts.
  - For instance, with an _Idle cycle period_ of 3, the motor alternates every 3 frames between low and high activity until the next beat starts.

## Configuring song offsets in ARCADE modes

![offsets](https://github.com/afska/piugba/assets/1631752/cb8b3c3a-da4d-45bc-b425-ed2f4ed8df0b)

If a song/chart doesn't feel right or you're getting too many greats/goods instead of perfects, it may be out of sync. To fix that, you can enable **Offset editing**.

Once enabled, use *SELECT + L/R* on the Song Selection screen to adjust the chart offset, which will be recorded in the save file. In this mode, you can see which charts have different offsets, as they are labeled as 'a', 'b', etc. If the charts are labeled as '!', it means that they all have the same offset.

If all songs need the same correction, you can also set a **Global offset** in the _Custom Offsets_ menu.

## Mark a song as defective in ARCADE modes

![defective](https://github.com/afska/piugba/assets/1631752/e2376570-8668-4961-9905-894c89176996)

If you find a song/chart that doesn't work well, you can **mark it as defective**, so the next time you'll remember that you shouldn't play that chart.

To do it, hold **START** + **SELECT** right after you confirm the song (while the pixel animation is still playing). If you do it right, the game will return to the selection screen and show an X over the song's thumbnail.

## Conflicts

Due to hardware limitations, some options conflict with others:
- On _EZ Flash Omega/OmegaDE_:
  * _Background videos_ will be temporarily disabled during _Multiplayer mode_ or _Training mode_.
  * _High-quality audio_ won't be available on menus or outside normal gameplay.
- _High-quality audio_ won't be used on _Multiplayer mode_ or when _Training mode_ is active.
- _Background videos_ might lag on the _GB Micro_ when using _Multiplayer mode_.
- _Cartridge Rumble_ may not work when _HQ mode_ is active; flash carts don't like this.
- _SRAM LED Blink_ won't work when _HQ mode_ is active; the LED will be always ON since the GBA will be accessing the _SD card_ at all times.
- _Link Port (I/O)_ integrations (like Blink or Rumble) won't work on _Multiplayer mode_, as the Link Port will be used for communication.
- _PS/2 input_ and _HQ mode_ can't be enabled at the same time.
- _Multiplayer mode_ cannot be used while _PS/2 input_ is enabled.