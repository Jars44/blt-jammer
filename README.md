# blt-jammer

> **Exploration Project**
>
> This repository is a personal exploration project. I built it to try ideas out and learn in public, so expect unfinished edges and changing directions. It is not maintained as a finished product.

## Description

This is a PlatformIO project for an ESP32 board, written in C++ for the Arduino framework. The single sketch, `src/main.cpp`, moves a WiFi station interface across channels 1 to 13 while it cycles Bluetooth Low Energy advertising across channels 37, 38, and 39.

Startup happens in `setup()`. The sketch opens the serial port at 115200 baud, releases the memory reserved for classic Bluetooth, initializes the Bluetooth controller in BLE mode only, and brings up the Bluedroid stack. If any of those steps fails, `setup()` prints a failure message and returns. It then stops and deinitializes WiFi, initializes it again with `esp_wifi_init(NULL)`, sets `WIFI_MODE_STA`, and starts it.

After that setup, the sketch sets `ch` and `ch1` to 1, selects WiFi channel 1, and starts BLE advertising on channel 37. The main loop then keeps calling two routines. `rapidChannelHop()` increments the WiFi channel, wraps back to 1 after channel 13, increments the BLE counter, wraps it after 3, and waits 5 ms. `floodBLEAdvertising()` stops and restarts advertising on channel indices 0, 1, and 2 in turn, with a 10 ms delay after each one. Each channel change is written to the serial port.

`setWiFiChannel()` calls `esp_wifi_set_channel()` with `WIFI_SECOND_CHAN_NONE`. `setBLEAdvertisingChannel()` stops advertising, builds `esp_ble_adv_params_t` values with `adv_int_min` set to `0x20`, `adv_int_max` set to `0x40`, `adv_type` set to `ADV_TYPE_IND`, and `own_addr_type` set to `BLE_ADDR_TYPE_PUBLIC`, then sets `channel_map` from a single bit so only one of channels 37, 38, or 39 is used at a time. It starts advertising again with `ADV_FILTER_ALLOW_SCAN_ANY_CON_ANY`.

Two global variables, `flag` and `flagv`, are declared for tracking channel direction and are reset to 0 in `setup()`. No other code in the sketch reads them, and the direction logic in `rapidChannelHop()` always counts upward and wraps.

## Project Contents

- `src/main.cpp`: The whole sketch. It includes `WiFi.h`, `esp_wifi.h`, `esp_bt.h`, `esp_bt_main.h`, and `esp_gap_ble_api.h`, defines `setWiFiChannel()`, `setBLEAdvertisingChannel()`, `floodBLEAdvertising()`, and `rapidChannelHop()`, and holds `setup()` and `loop()`.
- `platformio.ini`: PlatformIO configuration with one environment, `[env:esp32dev]`. It sets `platform = espressif32`, `board = esp32dev`, `framework = arduino`, `build_flags = -Os`, and `board_build.partitions = huge_app.csv`. There are no `lib_deps` entries, so the sketch relies on the libraries and headers that ship with the Arduino framework for ESP32 instead of extra packages.
- `include/README`: Default PlatformIO file explaining that this folder is for project header files. The project has no header files of its own.
- `lib/README`: Default PlatformIO file explaining that this folder is for project libraries. The project keeps no project-specific libraries in this folder.
- `test/README`: Default PlatformIO file explaining the test folder and unit testing. The project has no test files.
- `.vscode/extensions.json`: VS Code settings recommending `platformio.platformio-ide` and listing `ms-vscode.cpptools-extension-pack` as unwanted.
- `.gitignore`: Excludes `.pio`, `.vscode/.browse.c_cpp.db*`, `.vscode/c_cpp_properties.json`, `.vscode/launch.json`, and `.vscode/ipch` from Git.
- `LICENSE`: MIT License text for this repository.
- `CONTRIBUTING.md`: Notes on sending changes to this repository.
- `CODE_OF_CONDUCT.md`: Community standards for taking part in this project.
- `SECURITY.md`: How to report a security problem.
- `.github/PULL_REQUEST_TEMPLATE.md`: Template used for pull requests.

## Project Structure

```text
.gitignore
.vscode/
.vscode/extensions.json
include/
include/README
lib/
lib/README
platformio.ini
src/
src/main.cpp
test/
test/README
.github/
.github/PULL_REQUEST_TEMPLATE.md
CODE_OF_CONDUCT.md
CONTRIBUTING.md
LICENSE
README.md
SECURITY.md
```

## Running the Project

Prerequisites: PlatformIO with the `espressif32` platform for the `esp32dev` board and the `arduino` framework, as set in `platformio.ini`. No extra `lib_deps` packages are listed there.

```bash
pio run -e esp32dev
pio run -e esp32dev -t upload
```

After upload, connect to the serial port at 115200 baud to follow the output. `setup()` prints `Starting ESP32 jammer with aggressive WiFi and BLE jamming`, then prints `WiFi channel set to: 1` and `BLE advertising channel set to: 37`. From there `loop()` keeps alternating the two routines, so the serial output keeps reporting new WiFi channels from 1 to 13 and BLE advertising channels 37, 38, and 39 in rotation.

The sketch addresses no GPIO pins and reads no sensors, buttons, or displays. The code describes no wiring beyond powering the board and connecting it for upload and serial output.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for the full text.
