## Build the C++ firmware

Use Python 3.12 and PlatformIO Core 6.2.0 to match the documented toolchain. The `ezsbc_feather` environment selects the pinned pioarduino platform and ESP-IDF SDK for this build. [PlatformIO Core installation](https://docs.platformio.org/en/stable/core/installation/) · [Firmware build settings](https://github.com/Nkawu/coffee-scale-firmware-cpp/blob/main/platformio.ini)

Clone into a path without spaces. On macOS, run `pwd -P` to check the physical path of both the checkout and the PlatformIO Core directory. [PlatformIO ESP-IDF path limitations](https://docs.platformio.org/en/stable/frameworks/espidf.html#limitations)

```sh
git clone https://github.com/Nkawu/coffee-scale-firmware-cpp.git
cd coffee-scale-firmware-cpp
pio --version
pio run -e ezsbc_feather
```

If `pio` is missing, open the PlatformIO IDE terminal or install the Core shell commands. Once the build succeeds, plug in only the target Feather with a USB data cable and run `pio device list`. Identify its serial port, for example `/dev/cu.usbserial-…` on macOS, `/dev/ttyUSB0` on Linux or `COM3` on Windows. Comparing the list before and after connecting the board can identify the right port. [PlatformIO serial-port listing](https://docs.platformio.org/en/stable/core/userguide/device/cmd_list.html)

## Back up a scale that already has firmware

Switching from MicroPython replaces the bootloader, partition table and application. Save a full-flash backup and verify it against the ESP32 before uploading. Keep the backup private and outside the source checkout. Save any MicroPython calibration notes separately so you have them for a rollback.

Install Espressif esptool v5 if needed. The following commands use an example port and home-directory filenames. Substitute the detected port and choose a fresh backup filename. Close any serial monitor first.

```sh
python -m pip install 'esptool>=5,<6'
esptool --chip esp32 --port /dev/ttyUSB0 --after no-reset read-flash 0 ALL ~/coffee-scale-before-cpp.bin
esptool --chip esp32 --port /dev/ttyUSB0 verify-flash 0 ~/coffee-scale-before-cpp.bin
```

Continue only after the backup read and verification succeed. A new board with no installation to preserve can proceed directly to upload. [Espressif flash read commands](https://docs.espressif.com/projects/esptool/en/latest/esp32/esptool/basic-commands.html#read-flash-contents-read-flash) · [Flash verification](https://docs.espressif.com/projects/esptool/en/latest/esp32/esptool/advanced-commands.html#verify-flash-data-verify-flash)

## Upload and check startup

Keep the weighing platform empty. Substitute your actual port in both commands. PlatformIO writes the build’s bootloader, partition table and application at the proper offsets.

```sh
pio run -e ezsbc_feather -t upload --upload-port /dev/ttyUSB0
pio device monitor --port /dev/ttyUSB0 --baud 115200
```

Expect the startup logo followed by a zero reading. The serial console should report `HX711 tare done` and then `weight_valid=1`. If the display says `PRESS TARE`, make sure the empty platform is still and tap the right button. Close the monitor before another upload. If upload cannot open the port, check for a charge-only cable, a busy serial monitor or an incorrect port.

Run the [on-screen calibration](Operate-and-calibrate#on-screen-calibration) on a newly assembled scale. Check that the 100 g reference settles to about 100 g, that removing it returns the reading close to zero, and that sleep, wake and Bluetooth reconnection work.

[Operate and calibrate](Operate-and-calibrate) · [Project README and source](https://github.com/Nkawu/coffee-scale-firmware-cpp)
