# Bootloader — OpenblF405RGT6

Shared ArduPilot/PX4 bootloader for the OpenblF405RGT6 board.

- Board id `18880`, flash magic `OPENBLF405`
- Load address `0x08000000`, size **32,772 B** (`openbl_f405_bootloader.bin`)
- Intel HEX equivalent: `openbl_f405_bootloader.hex`
- SHA-256 (bin): `b58e2395c75cda69a7200fe7f56bb36d4c5505ff44269aebcdf2cbe0be1a86be`

## Origin and compatibility

This image is the ArduPilot application bootloader (`AP_Bootloader`, GPLv3) for this board, extracted from the original full-chip backup. It:

- enumerates on USB as `ArduPilot/APM bootloader` (VID:PID `1209:5741`);
- jumps to the application at `0x08010000`;
- honours the STM32 RTC backup register flags written by PX4 `board_configure_reset`, so APM and PX4 can share it;
- reserves the 16 KB sector at `0x08004000` for APM parameters.

> **Note**: an earlier 15,580 B bootloader binary previously shipped in this directory came from a local build and does **not** enumerate on USB. It has been replaced by the working 32,772 B image above.

## Flashing

```bash
STM32_Programmer_CLI.exe -c port=USB1 -e all
STM32_Programmer_CLI.exe -c port=USB1 -w openbl_f405_bootloader.bin 0x08000000 -v
STM32_Programmer_CLI.exe -c port=USB1 -w openbl_f4bl_default.bin     0x08010000 -v
```

Enter DFU by holding **BOOT0** while plugging USB. Full-package instructions: [`../../../built已编译固件/README.md`](../../../built已编译固件/README.md).

## Known behaviour

- A PX4 shell `reboot` may leave the board sitting in this bootloader (it reprograms the RTC backup flags). Remove and re-apply power to boot the application.
- After flashing, always power-cycle before use.
