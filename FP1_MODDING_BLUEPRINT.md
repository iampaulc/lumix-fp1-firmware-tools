# Panasonic Lumix DMC-FP1 - Reverse Engineering & Modding Blueprint

- **Firmware**: `FP1__V11.bin` (v1.10, 7652864 bytes)
- **MD5**: `6999bafb564bc7da2de1e96c4f3318a8` (verified)
- **SHA-256**: `38df81da353af8f9a9e78e9c14f5d5abbe21087d30e02f8b4ca455b82a383fb2`
- **SDRAM VMA**: `0x55b80000`
- **Ghidra 12.2 C**: **8,260 functions** (99.96% clean, 341,427 lines, 8.23 MB)

## Partitions (13)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x2f0000` (3008 KB) | `0x00010000` |
| `02` | `storage` | `0x2f4600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x2f4600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x2f6600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x2f8600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x2fb600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x300600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `opedata` | `0x310600` | `0x28000` (160 KB) | `0x00620000` |
| `09` | `osdover` | `0x338600` | `0x240000` (2304 KB) | `0x00648000` |
| `10` | `osddata` | `0x578600` | `0x168000` (1440 KB) | `0x00888000` |
| `11` | `ninsho_fc2` | `0x6e0600` | `0x1c000` (112 KB) | `0x01120000` |
| `12` | `frame_pack` | `0x6fc600` | `0x50000` (320 KB) | `0x0113c000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: FP1 v1.10 ===
Partitions: 13
Program VMA (detected): 0x55b80000
Free Code Cave (0xFF) : 0x2b7cb4..0x2effff (224.8 KB)
  DMC-          -> 0xff10:"DMC-FP1", 0x232f14:"DMC-GF1"
  .upd          -> 0x26694b:"A:\\FP1e.upd", 0x266956:"A:\\FP1.upd"
  .AHX          -> 0x26695f:"\\FP1.AHX", 0x266969:"\\FP1E.AHX"
  FIRMWARE.BIN  -> 0x243359:"B:\\FIRMWARE.BIN", 0x243369:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x24333b:"UB:\\ROMDATA.BIN", 0x24334a:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x219c8b:"UB:\\SETUP.ADJ", 0x219c99:"A:\\SETUP.ADJ"
  .RW2          -> 0x245c5a:".RW2", 0x266a6c:".RW2"
  .RAW          -> 0x245c60:".RAW", 0x266a66:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0xeeb20
```
