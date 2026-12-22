# Balloon Babe

![Balloon Babe](images/banner.png)

Help her pump up her balloon! She jumps on a long-stroke foot pump: every landing rides the plate down
and pushes air into the balloon. Time each jump for the moment the pump bottoms out, because timing is
everything. After 11 seconds the balloon slips off the nozzle and leaks its way up into the sky, past the
clouds, the birds and the planes, into the stars. How high can you get it?

By **Jay Chugstein** (jaychugstein) · MIT License · **Arduboy FX / FX-C** (uses the FX flash chip).

## Get it

- **In your browser:** [play it now](https://jaychugstein.github.io/Balloon-Babe/) (works on phones too)
- **On your Arduboy, the easy way:** [open this page and click once](https://jaychugstein.github.io/Arduboy-Collection/). It puts all 15 of my games on an FX or FX-C, this one included, and replaces what's on there now
- **Just this game, on an Arduboy FX-C** (USB-C socket): [download BalloonBabe-FX-C.arduboy](https://github.com/jaychugstein/Balloon-Babe/raw/main/release/BalloonBabe-FX-C.arduboy)
- **Just this game, on an Arduboy FX** (micro USB socket): get BalloonBabe.arduboy from [Releases](https://github.com/jaychugstein/Balloon-Babe/releases/latest)
- To put a download on, open the [Arduboy Web Flasher](https://bateske.github.io/ArduboyWebFlasher/) in Chrome or Edge and pick the file
- **On your POOM:** [install it from this page](https://jaychugstein.github.io/POOM-Apps/#arduboy)
- **All 15 of my games together:** [The Jay Chugstein Collection](https://github.com/jaychugstein/Arduboy-Collection)

![](images/screenshot1.png) ![](images/screenshot2.png)
![](images/screenshot3.png) ![](images/screenshot4.png)
![](images/screenshot5.png) ![](images/screenshot6.png)
![](images/screenshot7.png) ![](images/screenshot8.png)

## Controls

B (the outer button) is the main button, and the game shows B wherever it shows a button. A does exactly the same thing everywhere, so either one works.

| Button | What it does |
|---|---|
| B or A (hold) | A big, full-height jump |
| B or A (tap) | A small hop |
| B or A | Start · next screen · show the whole speech bubble / turn the page |
| Up / Down | Sound on or off (sound screen) |
| Right (or B / A) | Play again (score screen) |
| Left | Back to the title (score screen) |

## How a round works

- After the title comes the sound screen, then she explains how to play in two speech bubbles.
- 3, 2, 1, JUMP! She starts standing on the pump, pushed all the way down.
- Each landing rides the plate down under her weight, pushing air into the balloon the whole way
  (a full stroke). A big held jump gives the plate time to spring all the way back up; a little hop lands on
  it halfway, for a shorter stroke and less air. Every landing adds at least a little air.
- Jump again right as the plate bottoms out. On-the-beat jumps in a row push more air per stroke.
- The gauge on the hose shows how full the balloon is. It's full only after a near-perfect round.
- After 11 seconds the balloon slips off and flies. A fuller balloon leaks longer and pushes harder, so it
  goes higher: clouds (20-70 ft), birds (70-130 ft), planes (130-190 ft), then twinkling stars.
  Your height is the highest point any part of the balloon reaches, full or empty; when it runs out of air,
  the height is stamped on the screen.

## Scoring

- Every jump scores **5 to 75** points: timing (how close your press was to the moment the plate bottomed
  out, measured to the millisecond, 0 points at 300 ms off) times height (a full, held jump).
  Within about 40 ms with a full jump is a **PERFECT** (with a ding).
- Every jump gets a cheer, one of 30, from PERFECT! and FLAWLESS! down to KEEP GOING! and STAY CUTE!
- **Score = jump points + height in feet.** Your best score is saved, and the sign on the title screen takes turns showing it.

## Install

Load `release/BalloonBabe.arduboy` (FX) or `release/BalloonBabe-FX-C.arduboy` (FX-C) with any FX-aware uploader (for example the Arduboy Web Flasher or the
Arduboy-Python-Utilities), or the `.hex` together with `release/BalloonBabe-fxdata.bin` (these loose files are for the FX). Add it to an FX
cart image the usual way to play it on an Arduboy FX / FX-C.

The game is built with `ARDUBOY_NO_USB` to save space, like most cart games: to upload something else
afterwards, press reset when the uploader asks.

## Building from source

The sketch is in `BalloonBabe/` and needs the **Arduboy2**, **ArduboyFX** and **ArduboyTones** libraries.

* **Arduino IDE:** open `BalloonBabe/BalloonBabe.ino`, pick an Arduboy FX board, compile, then upload
  `BalloonBabe/fxdata/fxdata.bin` as the FX data.
* **Command line:** `./build.sh` (set the library paths at the top) → `build/BalloonBabe.hex`.

All the art is drawn by Python scripts in `art/` (needs numpy, scipy and Pillow; the logo uses the
Noto Sans CJK Black and Poppins Bold fonts) and packed into the FX data:

```
cd art
python3 babe2.py && python3 export.py      # her sprite: 6 poses, the bouncing chest, the skirt -> BalloonBabe/sprites.h
python3 portrait.py && python3 logo4.py    # the talking portrait, the title logo and the sound screen words
python3 fxpack.py                          # writes BalloonBabe/fxdata/fxdata.bin and BalloonBabe/fxdata.h
```

`BalloonBabe/font.h` is the Arduboy2 5x7 font.

## Browser version

`docs/` is a small web page that runs the real game files in the
[Ardens](https://github.com/tiberiusbrown/Ardens) emulator (MIT, by Peter Brown). It's served by GitHub
Pages from the `docs` folder.

## Credits

Made by Jay Chugstein (jaychugstein). I didn't make the parts below. These people did, and I'm grateful to every one of them.

| What | Who | Licence |
| --- | --- | --- |
| [Arduboy2](https://github.com/MLXXXp/Arduboy2), including its small letters | Scott Allen, from the [Arduboy library](https://github.com/Arduboy/Arduboy) by Kevin Bates and others | BSD-3-Clause |
| [ArduboyFX](https://github.com/MrBlinky/ArduboyFX) | Mr.Blinky | CC0 |
| [ArduboyTones](https://github.com/MLXXXp/ArduboyTones) | Scott Allen | MIT |
| [Arduino AVR core](https://github.com/arduino/ArduinoCore-avr) | Arduino and its contributors | LGPL-2.1 |
| [Ardens](https://github.com/tiberiusbrown/Ardens), the emulator that runs the browser version | Peter Brown | [MIT](docs/ARDENS_LICENSE.txt) |
| [Poppins](https://github.com/itfoundry/Poppins) lettering | Indian Type Foundry | SIL Open Font License |
| [Noto](https://github.com/notofonts) lettering | Google, with Adobe for the CJK fonts | SIL Open Font License |
| [DejaVu](https://github.com/dejavu-fonts/dejavu-fonts) lettering | The DejaVu team, based on Bitstream Vera | Bitstream Vera licence |

The [Arduboy](https://www.arduboy.com) was created by Kevin Bates. This is a fan-made game. It isn't made, approved or supported by Arduboy.

## License

MIT. See [LICENSE](LICENSE).
