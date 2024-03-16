# HELLO. WHAT A LOVELY DAY

## File mangling

### Unmangling algorithm

"RLE algorithm on steroids" adapted from [this implementation](https://gist.github.com/samunders-core/1acaadc064f203e4f2ab769c7dfabeda) by [@samunders-core](https://github.com/samunders-core).

### Mangling algorithm (beta)

Partial implementation: 0x00 to 0x3F (read bytes from input) and 0x60 to 0x6F (clone last byte in output).

Although using this function to mangle files and then unmangling them should produce a perfect copy of the original, the mangled files crash retail versions of Whiplash for some reason.

## File formats

### Bitmap files (.BM, .DRH)

Raw bitmaps. Each byte represents a pixel and specifies the position in the palette to be used (0-255).

* **Full screen graphics** (e.g. `WINNER.BM`): 640 x 480 pixels
* **Car textures** (`XAUTO.BM` for normal, `YAUTO.BM` for advanced etc.): 64 x 3456 pixels (54 squares of 64 x 64)
* **Track textures** (`TRACK1.DRH` etc.): 64 pixels wide, varying heights
* `GENTEX.DRH` contains the start lights, fire, smoke and **FATALITY** sprites.

### Palette files (.PAL)

RGB triplets using 6 bits per channel (each byte has a maximum value of 63).

All palette files supplied with the game have 256 colours (768 bytes) and may have some colours unused. However, the game can accept smaller palettes.

Note: `FRONTEND.PAL` is used for the background graphics _and_ the cars on the menu screen.

**Bitmap Creator example**

87 colours added to `FRONTEND.PAL` at position 25:

![Whiplash XP](https://private-user-images.githubusercontent.com/162820551/313399601-28e693ef-c6df-4aec-a88b-76bae2f6ef98.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTA1ODY5MjAsIm5iZiI6MTcxMDU4NjYyMCwicGF0aCI6Ii8xNjI4MjA1NTEvMzEzMzk5NjAxLTI4ZTY5M2VmLWM2ZGYtNGFlYy1hODhiLTc2YmFlMmY2ZWY5OC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzE2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMxNlQxMDU3MDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT04MzFkODk3ZjZmYzFlZjFjMDNiOGE0Zjc3MGEyMTJmMDVkMzVhODg2M2ZjZDg4MTE3NmRiNTY5OWFjZDJiNzE2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.DtnWeeQE0jXCmd8edS1lEOuh54jPpbhM53U2qRZ2iHQ)
### Track files (.TRK)

Plaintext files containing length, geometry, signs, stunts, textures and race information.

Track file resources:

* [Detailed specification of track file structure](https://wiki.get-good.net/index.php?title=Modding_Whiplash/Fatal_Racing#TRK_file_structure)
* [Track editor](https://github.com/Zizin13/Roller) by [@Zizin13](https://github.com/Zizin13/)

### MIDI files (.HMP)

HMP MIDI format, 31st January 1995 revision. Files start with `HMIMIDIP013195`.

### Wave files (.RAW, .KC)

11025 Hz 8 bit mono PCM.

**.KC files** are activated by the TOPTUNES cheat and have some additional obfuscation. The exact algorithm is currently unknown but `Abs(sample[i] - sample[i - offset])` with `offset` set to 0x180 or 0x480 can produce some vaguely discernable audio (along with a lot of static).

KC _might_ stand for Kevin Crossley, Fatal Racing/Whiplash's track designer.