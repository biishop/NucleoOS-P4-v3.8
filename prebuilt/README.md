# Prebuilt binaries — ESP32-P4 rev v3.x boards ONLY

Built from this fork's sources (ESP-IDF v5.5.6, chip rev min 3.0). **These binaries will NOT
boot on rev v0/v1 boards** — use the official NucleoOS release for those.

Tested on a Guition JC1060P470C_I (10.1", 1024×600, ESP32-P4 rev v3.2).

## One-command flash (erases nothing else, writes everything needed)

```
pip install esptool
esptool --chip esp32p4 --port COM_X -b 460800 write-flash 0x0 nucleos-p4-v3-full.bin
```

(`COM_X` = your board's serial port; on Linux/macOS something like `/dev/ttyACM0`.
On esptool v4.x the command is spelled `write_flash`.)

## Individual images (same content as the merged file)

| Offset   | File                 |
|----------|----------------------|
| 0x2000   | bootloader.bin       |
| 0x8000   | partition-table.bin  |
| 0xf000   | ota_data_initial.bin |
| 0x20000  | nucleo-recovery.bin  |
| 0x120000 | nucleos-anima.bin    |

```
esptool --chip esp32p4 --port COM_X -b 460800 write-flash \
  0x2000 bootloader.bin 0x8000 partition-table.bin 0xf000 ota_data_initial.bin \
  0x20000 nucleo-recovery.bin 0x120000 nucleos-anima.bin
```

## Troubleshooting

- If flashing fails with write timeouts or "Invalid head of packet" on the board's USB-Serial/JTAG,
  try esptool **v4.14** (`pip install "esptool==4.14"`) — some esptool v5 stubs misbehave on
  these boards. Do **not** use `--no-stub` for reads: on this hardware it silently returns
  corrupt data.
- If the port doesn't show up, hold BOOT while plugging in the USB-C (the port next to BOOT).
- **Never install the official NucleoOS OTA updates on a v3.x board** — they are rev v0/v1
  builds and will not boot. Update from this fork instead.
