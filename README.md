# Eden Game Overrides Database

A curated collection of game-specific settings for the Eden Emulator.

## Usage
The `overrides.ini` file can be loaded by the emulator and applies settings for games with known required settings.

Overrides and settings curated in this list are **not recommended settings**.

For recommended settings, please visit [EmuReady.com](https://www.emuready.com/)

## How to use
Download and place the `overrides.ini` in Eden's Cache Directory
- Windows: `%appdata%/eden/cache/overrides.ini`
- Linux: ``
- Android: ``
- MacOS: ``

## Syntax
```
; Comment
[TitleID]
setting=value

; With optional  conditions (optional)
[TitleID | OS:Windows, Vendor:Nvidia, CPU:JIT]
setting=value
```

## **Conditions**
- `OS` - Windows, Linux, MacOS, Android, FreeBSD, OpenBSD, Solaris, etc.
- `Vendor` - Nvidia, AMD, Intel, Apple, Qualcomm, ARM, Imagination, Microsoft
- `CPU` - JIT, NCE

## Available Settings
See here: (tbd)

## Examples
```
; FINAL FANTASY TACTICS - JIT has multicore issues
[010038B015560000 | CPU:JIT]
multicore=false

; Game A - Nvidia-specific fix
[0100000000000000 | Vendor:Nvidia]
async_gpu=false

; Game B - Desktop OS only
[0100000000000000 | OS:Windows, OS:Linux, OS:MacOS]
renderer_backend=vulkan

; Game C - Android + Qualcomm specific
[0100000000000002 | OS:Android, Vendor:Qualcomm]
gpu_accuracy=low
resolution=1x
```

## Specificity
When multiple sections match the same game, they are applied in order of specificity (least to most specific).

More specific conditions override less specific ones:
- [TitleID] — base (no conditions)
- [TitleID | OS:Windows] — single condition
- [TitleID | OS:Windows, Vendor:Nvidia] — multiple conditions

## Contributing
1. Fork this repository
2. Add your entries to overrides.ini
3. Create a Pull Request

**Note: Please add a comment with the game name above each entry and the reason why the override is necessary in the Pull Request.**