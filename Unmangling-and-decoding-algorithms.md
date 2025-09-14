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