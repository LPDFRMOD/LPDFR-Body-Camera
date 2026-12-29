# Third-party material

LPDFR Body Camera is LPDFRMOD's own work ([LICENSE.txt](LICENSE.txt)), except for the parts below. Each keeps its own
license. The full texts are in the [licenses](licenses) folder, which is also in the download.

## In `Bodycam.dll`

| What | Made by | License |
| --- | --- | --- |
| LPDFR's plugin interface (`lpdfr.h`, `lpdfr.hpp`) | LPDFRMOD | MIT, one of the two licenses those files offer. Text below |
| [ViceHook](https://github.com/0x000NULL/vicehook)'s SDK headers | Ethan Aldrich | MIT: [ViceHook-LICENSE.txt](licenses/ViceHook-LICENSE.txt) |
| Names of the game's functions, out of the GTA VI NativeDB | ScriptHook VI (`github.com/modpapi/scripthook-vi`, commit `505c54a`, no longer online) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changed: ViceHook turned the list into C++ functions |
| GCC's runtime libraries (libstdc++, libgcc) | Free Software Foundation | GPL 3 with the [GCC Runtime Library Exception](licenses/GCC-Runtime-Library-Exception.txt), which allows them in programs under any license |
| The MinGW-w64 runtime | the mingw-w64 project and others | [MinGW-w64-runtime.txt](licenses/MinGW-w64-runtime.txt) |
| winpthreads | the mingw-w64 project, Lockless Inc. | MIT and BSD: [winpthreads.txt](licenses/winpthreads.txt) |

The NativeDB's license covers only what its contributors made. It gives no rights to GTA VI or anything else of Rockstar
Games or Take-Two.

The tones are made by the plugin itself. They aren't a recording of a real camera.

## The camera model

The camera's shape is LPDFRMOD's own. The two files in `loose\lpdfr_bodycam\stream` have the layout the game wants for a
small prop, and a prop's material settings with references to two textures that are in your copy of the game, so the game can
draw them. No texture, sound or 3D model of the game is in them.

## Needed, but not included

- [LPDFR](https://github.com/LPDFRMOD/LPDFR): GPL-3.0-or-later
- [ViceHook](https://github.com/0x000NULL/vicehook), by Ethan Aldrich: MIT
- [vicerpf's mod loader](https://github.com/0x000NULL/vicerpf-modloader) (`vicerpf_mods.dll`), by Ethan Aldrich: MIT

## LPDFR's plugin interface: MIT

```
Copyright (c) 2026 LPDFRMOD

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Trademarks

GTA VI is a trademark of Take-Two Interactive. Axon is a trademark of Axon Enterprise, Inc. LPDFR Body Camera isn't made,
approved or supported by either of them.
