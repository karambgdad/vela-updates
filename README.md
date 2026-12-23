# Vela updates

Installers of Vela, a web browser for Windows, and the signed list of versions it uses to update itself.

* Every version is a [release](../../releases) of its own, with one file: `VelaSetup-<version>-win-x64.exe`.
* The release `updates` holds the list, `vela-updates.txt`. Vela reads it once a day.

Vela only installs what is on this list, and only when the list carries a signature of a key that is built into it.
The source code is not in this repository.
