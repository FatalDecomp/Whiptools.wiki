Game files are obfuscated in the release versions of _Fatal Racing_ and _Whiplash_ using one or both of the following processes:
* **Mangling**: "RLE algorithm on steroids"
* **Encoding**: Fibonacci-like XOR cipher stream.

No obfuscation is used in the _Fatal Racing_ demo or beta.

# File unmangling

The Whiptools unmangler is adapted from [this implementation](https://gist.github.com/samunders-core/1acaadc064f203e4f2ab769c7dfabeda) by [@samunders-core](https://github.com/samunders-core).

## Mangled file specification

### File header

4-byte header denoting the length of the unmangled file.

### Control byte

One of eight functions is performed depending on the control byte (next unread byte). Gremlin's original unmangler implementation examines the top bits of the control byte to determine the required function as follows:
<table>
  <tr>
    <th colspan="5">Literal / Diff / Repeat<br><code>0xxxxxxx</code></th>
    <th colspan="3">Block<br><code>1xxxxxxx</code></th>
  </tr>
  <tr>
    <th rowspan="3">Literal<br><code>00xxxxxx</code></th>
    <th colspan="4">Diff / Repeat<br><code>01xxxxxx</code></th>
    <th rowspan="3">Short block<br><code>10xxxxxx</code></th>
    <th colspan="2">Medium / Long block<br><code>11xxxxxx</code></th>
  </tr>
  <tr>
    <th colspan="2">Diff<br><code>010xxxxx</code></th>
    <th colspan="2">Repeat<br><code>011xxxxx</code></th>
    <th rowspan="2">Medium block<br><code>110xxxxx</code></th>
    <th rowspan="2">Long block<br><code>111xxxxx</code></th>
  </tr>
  <tr>
    <th>Byte diff<br><code>0100xxxx</code></th>
    <th>Word diff<br><code>0101xxxx</code></th>
    <th>Byte repeat<br><code>0110xxxx</code></th>
    <th>Word repeat<br><code>0111xxxx</code></th>
  </tr>
  <tr>
    <th><code>0x00</code> to <code>0x3F</code></th>
    <th><code>0x40</code> to <code>0x4F</code></th>
    <th><code>0x50</code> to <code>0x5F</code></th>
    <th><code>0x60</code> to <code>0x6F</code></th>
    <th><code>0x70</code> to <code>0x7F</code></th>
    <th><code>0x80</code> to <code>0xBF</code></th>
    <th><code>0xC0</code> to <code>0xDF</code></th>
    <th><code>0xE0</code> to <code>0xFF</code></th>
  </tr>
</table>

### Literal (`0x00` to `0x3F`)
Copy raw bytes from input to output.
* **Length:** 0 to 63 bytes (value of the control byte).

### Byte difference (`0x40` to `0x4F`)
Generate bytes based on the delta of the last 2 bytes in output. Each next byte = previous byte + delta.
* **Length:** `(control & 0x0F) + 3` (3 to 18 bytes).

### Word difference (`0x50` to `0x5F`)
Generate words based on the delta of the last 2 words in output. Each new word = previous word + delta.
* **Length:** `(control & 0x0F) + 2` (4 to 34 bytes).

### Byte repeat (`0x60` to `0x6F`)
Repeat the last byte in output multiple times.
* **Length:** `(control & 0x0F) + 3` (3 to 18 bytes).

### Word repeat (`0x70` to `0x7F`)
Repeat the last word in output multiple times.
* **Length:** `(control & 0x0F) + 2` (4 to 34 bytes).

### Short block (`0x80` to `0xBF`)
Clone 3 bytes from an earlier position in output.
* **Offset:** `(control & 0x3F)` (0 to 63 bytes).
* **Length:** 3 bytes.

### Medium block (`0xC0` to `0xDF`)
Clone multiple bytes from an earlier position in output, with offset and length from the next input byte.
* **Offset:** `((control & 0x03) << 8) + nextByte + 3` (3 to 1027 bytes).
* **Length:** `((control >> 2) & 0x07) + 4` (4 to 11 bytes).

### Long block (`0xE0` to `0xFF`)
Clone multiple bytes from an earlier position in output, with offset and length from the next 2 input bytes.
* **Offset:** `((control & 0x1F) << 8) + nextByte1 + 3` (3 to 8194 bytes).
* **Length:** `nextByte2 + 5` (5 to 260 bytes).

### Terminate output (`0x00`)
The input must end with a zero control byte.

## Original unmangler implementation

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