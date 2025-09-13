**HELLO. WHAT A LOVELY DAY**

# File unmangling

"RLE algorithm on steroids" adapted from [this implementation](https://gist.github.com/samunders-core/1acaadc064f203e4f2ab769c7dfabeda) by [@samunders-core](https://github.com/samunders-core). Files are mangled in the release versions of _Fatal Racing_ and _Whiplash_ but not in the _Fatal Racing_ demo or beta.

## Original unmangler

The _Actua Soccer/UEFA Euro 96 England_ source code was accidentally distributed on the [cover disc](https://archive.org/details/Joystick_Magazine_-_Numero_CD_071_-_Mai_1996) of issue 71 (May 1996) of French computer magazine _Joystick_, including the original unmangler implementation (`UNMANGLE.C`). The source code was later made available on the [Gremlin Archive](https://www.gremlinarchive.com/index.php/2017/03/08/actua-soccer-source-code/) under a CC BY-NC-ND 4.0 licence.

Note that `UNMANGLE.C` ignores the 4-byte header containing the unmangled file length and instead terminates the output when a zero control byte is found. However, the header is used by `SOUND.C` in _Fatal Racing/Whiplash_ (`loadfile` and `getcompactedfilelength`).

# File decoding

Encoding is applied to **.KC files** (cheat audio activated by TOPTUNES), `FATAL.INI` (configuration file) and `PASSWORD.INI` (cheat names). To decode these, apply a bitwise XOR against the Fibonacci-like sequence $a_n = a_{n-1} + a_{n-2}$ with the first byte XORed against $a_2$, defined by the following initial constants:

* .KC files: $a_0 = 115$, $a_1 = 150$

  Note .KC files must be unmangled first, then decoded.

* `FATAL.INI`: $a_0 = 77$, $a_1 = 101$

* `PASSWORD.INI`: $a_0 = 23$, $a_1 = 37$

  By decoding `PASSWORD.INI` in _Fatal Racing_ V2.0 builds or _Whiplash_ we can find two undocumented cheat names:

  * **PROCESS**: performs a Pentium FDIV bug check and changes to **TYPE A** if the bug is found or **TYPE B** if not
  * **CLONES**: not implemented.

`frontend.c` also calls this function with $a_0 = 43$ and $a_1 = 87$ to decode/re-encode the list of cheat names.

# File formats

## Wave files (.RAW/.RFR/.RGE/.RBP/.RSS and decoded .KC)

11025 Hz 8 bit mono PCM.

French (.RFR) and German (.RGE) audio files are included in the European release of _Fatal Racing_ alongside English audio (.RAW). The South American _Fatal Racing_ release contains Brazilian Portuguese (.RBP) and South American Spanish (.RSS) audio files.

KC likely stands for Kevin Crossley, the game's track designer.

## MIDI files (.HMP)

Human Machine Interfaces MIDI files. _Fatal Racing/Whiplash_ uses the January 31st 1995 revision of the .HMP format (`HMIMIDIP013195` header).

Whiptools can convert the more common original .HMP format (`HMIMIDIP` header) to the revised format. See [this page](https://github.com/Mindwerks/wildmidi/issues/75#issuecomment-42180759) for detailed specifications of these formats.

`sample-files/DEFAULT.HMP` is an example of the original format. More .HMP files in both formats are available [here](https://hydrogenaudio.org/index.php/topic,98935.0.html).

## Bitmap files (.BM, .DRH)

Raw bitmaps. Each byte represents a pixel and specifies the position in the palette to be used (0-255).

* **Full screen graphics** (e.g. `WINNER.BM`): 640 x 400 pixels
* **Car textures** (`XAUTO.BM` for normal, `YAUTO.BM` for advanced etc.): 64 x 3456 pixels (54 squares of 64 x 64)
* **Track textures** (`TRACK1.DRH` etc.): 64 pixels wide, varying heights
* `GENTEX.DRH` contains the start lights, fire, smoke and **FATALITY** sprites.

## Palette files (.PAL)

RGB triplets using 6 bits per channel (each byte has a maximum value of 63) as described [here](https://moddingwiki.shikadi.net/wiki/VGA_Palette).

All palette files supplied with the game have 256 colours (768 bytes) and may have some colours unused. However, the game can accept smaller palettes.

`FRONTEND.PAL` is used for the background graphics _and_ the cars on the menu screen. `media/Whiplash XP.png` uses 87 colours added to `FRONTEND.PAL` at position 25.

## Track files (.TRK)

Plaintext files containing length, geometry, signs, stunts, textures and race information.

Track file resources:

* [Detailed specification of track file structure](https://wiki.get-good.net/index.php?title=Modding_Whiplash/Fatal_Racing#TRK_file_structure)
* [Track editor](https://github.com/Zizin13/RollerTrackEditor) by [@Zizin13](https://github.com/Zizin13/)