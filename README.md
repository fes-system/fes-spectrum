# fes-spectrum

The ZX Spectrum core family for [FES](https://github.com/fes-system/fes): one
core, `fes.spectrum`, whose Model setting picks the 48K, the 128K / +2, the
+2A / +3 with its disk drive, or the Pentagon 128 with Beta 128.
[The core's README](cores/fes-spectrum/README.md) describes the machine.

| Directory | Contents |
| --- | --- |
| `cores/fes-spectrum` | The machine, its tests and its open-source toolchain build |
| `boards/de25nano/spectrum` | The DE25-Nano layer and its HDMI+PR shell persona |
| `boards/de25nano/producers` | The DE25 package producer |
| `scripts`, `tests` | Build, simulation and test scripts |
| `fes` | What fes needs to build and test this family (`core.toml`, `core.mk`) |

This is a native core family repository, cut from fes-system/fes with its
history. Its layout, its `fes/core.toml` contract and how fes builds it are
described in
[native core family repositories](https://github.com/fes-system/fes/blob/main/docs/native-core-repos.md).

No Sinclair or Amstrad ROM is part of this repository or a package: the kit
links the selected firmware in when a core is downloaded.

Licence: GPL-3.0-or-later, the same as fes ([LICENSE](LICENSE)).
