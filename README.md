# CHIP-8 Emulator

A single-file, dependency-free CHIP-8 emulator that runs directly from `index.html`.

![CHIP-8 emulator screenshot](assets/chip8-emulator-screenshot.jpg)

## Features

- Full CHIP-8 instruction set
- 64x32 canvas display with scaled pixels and subtle CRT glow
- Standard QWERTY hex keypad mapping
- Sound timer beep through WebAudio
- Embedded base64 ROM that starts immediately with no fetches
- Pause, reset, and emulation speed controls

## Controls

```text
CHIP-8 keypad    Keyboard
1 2 3 C          1 2 3 4
4 5 6 D          Q W E R
7 8 9 E          A S D F
A 0 B F          Z X C V
```

Open `index.html` in a browser to play.
