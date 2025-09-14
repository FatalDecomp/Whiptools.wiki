Game files are obfuscated in the release versions of _Fatal Racing_ and _Whiplash_ using one or both of the following processes:
* **Mangling**: "RLE algorithm on steroids"
* **Encoding**: Fibonacci-like XOR cipher stream.

No obfuscation is used in the _Fatal Racing_ demo or beta.

# File unmangling

The Whiptools unmangler is adapted from [this implementation](https://gist.github.com/samunders-core/1acaadc064f203e4f2ab769c7dfabeda) by [@samunders-core](https://github.com/samunders-core).

## Mangled file specification

### File header

4-byte header containing the length of the unmangled file.

### Control byte

One of eight functions is performed depending on the control byte (next unread byte):

<table>
  <tr>
    <th colspan="5" style="text-align:center;">Literal / Diff / Clone<br><code>0xxxxxxx</code></th>
    <th colspan="3" style="text-align:center;">Block<br><code>1xxxxxxx</code></th>
  </tr>
  <tr>
    <th rowspan="3" style="text-align:center;">Literal<br><code>00xxxxxx</code></th>
    <th colspan="4" style="text-align:center;">Diff / Clone<br><code>01xxxxxx</code></th>
    <th rowspan="3" style="text-align:center;">Short block<br><code>10xxxxxx</code></th>
    <th colspan="2" style="text-align:center;">Medium / Long block<br><code>11xxxxxx</code></th>
  </tr>
  <tr>
    <th colspan="2" style="text-align:center;">Diff<br><code>010xxxxx</code></th>
    <th colspan="2" style="text-align:center;">Clone<br><code>011xxxxx</code></th>
    <th rowspan="2" style="text-align:center;">Medium block<br><code>110xxxxx</code></th>
    <th rowspan="2" style="text-align:center;">Long block<br><code>111xxxxx</code></th>
  </tr>
  <tr>
    <th style="text-align:center;">Byte diff<br><code>0100xxxx</code></th>
    <th style="text-align:center;">Word diff<br><code>0101xxxx</code></th>
    <th style="text-align:center;">Byte clone<br><code>0110xxxx</code></th>
    <th style="text-align:center;">Word clone<br><code>0111xxxx</code></th>
  </tr>
  <tr>
    <th style="text-align:center;">0x00–0x3F</th>
    <th style="text-align:center;">0x40–0x4F</th>
    <th style="text-align:center;">0x50–0x5F</th>
    <th style="text-align:center;">0x60–0x6F</th> 
    <th style="text-align:center;">0x70–0x7F</th>
    <th style="text-align:center;">0x80–0xBF</th>
    <th style="text-align:center;">0xC0–0xDF</th>
    <th style="text-align:center;">0xE0–0xFF</th>
  </tr>
</table>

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