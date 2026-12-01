# fujifilm-x-m1-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-M1** (`FWUP0002.DAT`, v1.80).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-M1** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0002.DAT` (v1.80, 38.41 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `43d67afa1a2bc9ae8481bc0acf02cb085ed0f515122dcbd26addcae102cd1490` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x16025c.bin` | `0x16025c` | 32-bit | `0x61c400` | `0x69cdf8` | 1 | `decompiled/stream_00_0x16025c.c.gz` |
| `stream_01_0x2c025c.bin` | `0x2c025c` | 32-bit | `0xbf1a00` | `0xd985a4` | 1 | `decompiled/stream_01_0x2c025c.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0002.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0002.DAT
node open-camera-firmware.mjs unpack FWUP0002.DAT unpacked/
```
