**HELLO. WHAT A LOVELY DAY**

# File unmangling

"RLE algorithm on steroids" adapted from [this implementation](https://gist.github.com/samunders-core/1acaadc064f203e4f2ab769c7dfabeda) by [@samunders-core](https://github.com/samunders-core).

# File formats

## Bitmap files (.BM, .DRH)

Raw bitmaps. Each byte represents a pixel and specifies the position in the palette to be used (0-255).

* **Full screen graphics** (e.g. `WINNER.BM`): 640 x 480 pixels
* **Car textures** (`XAUTO.BM` for normal, `YAUTO.BM` for advanced etc.): 64 x 3456 pixels (54 squares of 64 x 64)
* **Track textures** (`TRACK1.DRH` etc.): 64 pixels wide, varying heights
* `GENTEX.DRH` contains the start lights, fire, smoke and **FATALITY** sprites.

## Palette files (.PAL)

RGB triplets using 6 bits per channel (each byte has a maximum value of 63).

All palette files supplied with the game have 256 colours (768 bytes) and may have some colours unused. However, the game can accept smaller palettes.

`FRONTEND.PAL` is used for the background graphics _and_ the cars on the menu screen.

### Bitmap Creator example

87 colours added to `FRONTEND.PAL` at position 25:

![Whiplash XP](https://github.com/ninjatobob/Whiptools/blob/861be1e5a194435069497495df881267810303f3/Whiptools/Resources/Whiplash%20XP.png)

## Track files (.TRK)

Plaintext files containing length, geometry, signs, stunts, textures and race information.

Track file resources:

* [Detailed specification of track file structure](https://wiki.get-good.net/index.php?title=Modding_Whiplash/Fatal_Racing#TRK_file_structure)
* [Track editor](https://github.com/Zizin13/RollerTrackEditor) by [@Zizin13](https://github.com/Zizin13/)

## MIDI files (.HMP)

HMP MIDI format, 31st January 1995 revision. Files start with `HMIMIDIP013195`.

## Wave files (.RAW) and cheat audio (.KC)

11025 Hz 8 bit mono PCM.

**.KC files** are activated by the TOPTUNES cheat and have additional obfuscation. The decoding algorithm is a bytewise XOR against a Fibonacci-like sequence defined by the initial constants 0x96 and 0x73 (so the first byte is XORed against 0x09, then second byte against 0x7C and so on).

KC likely stands for Kevin Crossley, Fatal Racing/Whiplash's track designer.