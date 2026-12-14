# blt-jammer

> **Exploration Project**
>
> This repository is a personal exploration project. I built it to try ideas out and learn in public, so expect unfinished edges and changing directions. It is not maintained as a finished product.

## Description

This is a PlatformIO project for the ESP32 written in C++ with the Arduino framework. The code in `src/main.cpp` switches WiFi channels and cycles BLE advertising channels 37, 38, and 39, with setup code that starts WiFi and Bluetooth before the loop runs.

## Project Contents

- `src/main.cpp`: ESP32 sketch code for WiFi channel changes and BLE advertising channel changes.
- `platformio.ini`: PlatformIO configuration for the `esp32dev` environment.
- `include/`: Folder for project header files. It currently holds the default PlatformIO README file.
- `lib/`: Folder for project libraries. It currently holds the default PlatformIO README file.
- `test/`: Folder for PlatformIO tests. It currently holds the default PlatformIO README file.
- `.vscode/extensions.json`: VS Code extension recommendations for this project.
- `.gitignore`: Files and folders excluded from Git.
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

Prerequisites: PlatformIO with the `espressif32` platform and toolchain for the `esp32dev` board, as set in `platformio.ini`.

```bash
pio run -e esp32dev
pio run -e esp32dev -t upload
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for the full text.
