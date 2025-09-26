Game files are obfuscated in the release versions of _Fatal Racing_ and _Whiplash_ using one or both of the following processes:
* **Mangling**: "RLE algorithm on steroids"
* **Encoding**: Fibonacci-like XOR cipher stream.

No obfuscation is used in the _Fatal Racing_ demo or beta.

# File unmangling

The Whiptools unmangler is adapted from [this gist](https://gist.github.com/samunders-core/1acaadc064f203e4f2ab769c7dfabeda) by [@samunders-core](https://github.com/samunders-core).

## Original implementation

The original unmangler (`UNMANGLE.C`) is part of the _Actua Soccer/UEFA Euro 96 England_ source code which was accidentally distributed on the [cover disc](https://archive.org/details/Joystick_Magazine_-_Numero_CD_071_-_Mai_1996) of issue 71 (May 1996) of French computer magazine _Joystick_. The source code was later made available on the [Gremlin Archive](https://www.gremlinarchive.com/index.php/2017/03/08/actua-soccer-source-code/) under a CC BY-NC-ND 4.0 licence.

Note that `UNMANGLE.C` ignores the 4-byte header containing the unmangled file length and instead terminates the output when a zero control byte is found. However, the header is used by `SOUND.C` in _Fatal Racing/Whiplash_ (`loadfile` and `getcompactedfilelength`).

## Mangled file specification

### File header

4-byte header denoting the length of the unmangled file.

### Control byte

One of eight functions is performed depending on the control byte (next unread byte). Gremlin's original unmangler implementation uses a bitwise decision tree to determine the required function as follows:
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
    <th><code>0x01</code> to <code>0x3F</code></th>
    <th><code>0x40</code> to <code>0x4F</code></th>
    <th><code>0x50</code> to <code>0x5F</code></th>
    <th><code>0x60</code> to <code>0x6F</code></th>
    <th><code>0x70</code> to <code>0x7F</code></th>
    <th><code>0x80</code> to <code>0xBF</code></th>
    <th><code>0xC0</code> to <code>0xDF</code></th>
    <th><code>0xE0</code> to <code>0xFF</code></th>
  </tr>
</table>

`0x00` is reserved for signalling the end of the mangled data.

### Literal (`0x01` to `0x3F`)
Copy raw bytes from input to output.
* **Length:** 1 to 63 bytes (value of the control byte).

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
* **Offset:** `(control & 0x3F) + 3` (3 to 66 bytes).
* **Length:** 3 bytes.

### Medium block (`0xC0` to `0xDF`)
Clone multiple bytes from an earlier position in output, with offset and length from the next input byte.
* **Offset:** `((control & 0x03) << 8) + nextByte + 3` (3 to 1026 bytes).
* **Length:** `((control >> 2) & 0x07) + 4` (4 to 11 bytes).

### Long block (`0xE0` to `0xFF`)
Clone multiple bytes from an earlier position in output, with offset and length from the next 2 input bytes.
* **Offset:** `((control & 0x1F) << 8) + nextByte1 + 3` (3 to 8194 bytes).
* **Length:** `nextByte2 + 5` (5 to 260 bytes).

## Mangler compression efficiency

The Whiptools mangler achieves a ~0.2% better overall compression ratio than the original mangled files from the US release of _Whiplash_ (282 files):

<table>
  <tr>
    <th>Mangler</th>
    <th>Total file size (bytes)</th>
    <th>Compression ratio</th>
  </tr>
  <tr>
    <td><b>Whiptools 1.4.5</b></td>
    <td><b>13,454,194</b></td>
    <td><b>40.90%</b></td>
  </tr>
  <tr>
    <td>Original mangled files</td>
    <td>13,521,972</td>
    <td>41.11%</td>
  </tr>
  <tr>
    <td>Whiptools 1.3.1</td>
    <td>15,855,211</td>
    <td>48.20%</td>
  </tr>
  <tr>
    <td><i>Unmangled</i></td>
    <td><i>32,892,331</i></td>
    <td><i>100.00%</i></td>
  </tr>
</table>

Similar results are achieved using the English and Brazilian Portuguese installations of _Fatal Racing_ (276 files each).

# File decoding

Encoding is applied to **.KC files** (cheat audio activated by TOPTUNES), `FATAL.INI` (configuration file) and `PASSWORD.INI` (cheat names). To decode these, apply a bitwise XOR against the Fibonacci-like sequence $a_n = a_{n-1} + a_{n-2}$ with the first byte XORed against $a_2$, defined by the following initial constants:

* .KC files: $a_0 = 115$, $a_1 = 150$

  Note .KC files must be unmangled first, then decoded.

* `FATAL.INI`: $a_0 = 77$, $a_1 = 101$

* `PASSWORD.INI`: $a_0 = 23$, $a_1 = 37$

  By decoding `PASSWORD.INI` in _Fatal Racing_ V2.0 builds or _Whiplash_ we can find two undocumented cheat names:

  * **PROCESS**: performs a Pentium FDIV bug check and changes to **TYPE A** if the bug is found or **TYPE B** if not.
  * **CLONES**: not implemented.

`FRONTEND.C` also calls this function with $a_0 = 43$ and $a_1 = 87$ to decode/re-encode the list of cheat names.