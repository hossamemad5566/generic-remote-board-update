# Generic IR Remote: board updates

Signed firmware files for the Generic IR Remote board. The files are in [Releases](../../releases).

| File name | Meaning |
|---|---|
| `wroom32e-4mb-502.bin` | board type `wroom32e-4mb` (ESP32-WROOM-32E, 4 MB), firmware number 502 |

The board checks every file before it installs it: our signature, the board type, and that the number is not older than the one it runs. A file that fails stays out, and the board keeps its firmware.

A release marked **Pre-release** is a test version, signed with test keys. Do not use it on a finished product.

`latest.json` tells the phone app which release is the newest: `release` for finished products, `test` for boards with test keys. It is only a pointer. The board trusts the signature inside the file, not this list.
