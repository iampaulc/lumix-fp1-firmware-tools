# Panasonic Lumix DMC-FP1 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering and full **Ghidra MN103S C decompilation (8,260 functions / 341,427 lines of C)** for the **Panasonic Lumix DMC-FP1** (v1.10, MN103S / AM33, uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **Firmware Format (UPD `encMode=1`)**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip.
  - MD5: `6999bafb564bc7da2de1e96c4f3318a8`.
  - SHA-256: `38df81da353af8f9a9e78e9c14f5d5abbe21087d30e02f8b4ca455b82a383fb2`.
- **Full C Decompilation Included (`decompiled/fp1_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x55b80000`** (`mn10300:LE:32:default`).
  - **8,260 functions** decompiled (**99.96% clean**, **341,427 lines of C**, ~8.23 MB) + searchable index (`decompiled/functions_index.txt`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/fp1_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x55b80000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `FP1__V11.bin` | Official v1.10 firmware image |
| `FP1_MODDING_BLUEPRINT.md` | Memory map, SDRAM base & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fp1_program.elf auto
```
