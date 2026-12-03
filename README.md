# CAMERA

Embedded camera and payload firmware based on Apache NuttX RTOS, providing configurable board support, build options, filesystem setup, and runtime applications for satellite camera operations.

## Overview

This repository provides the Apache NuttX RTOS source and configuration used for the CAMERA subsystem. It combines the RTOS kernel, board support, application configuration, and payload-specific settings needed to build and run embedded camera firmware.

The project addresses:

- Providing a configurable RTOS platform for camera hardware.
- Supporting payload firmware, peripherals, and filesystem operations.
- Building the camera subsystem using CMake, Make, and Kconfig.
- Maintaining reproducible board and LittleFS configurations.

## Features

- Apache NuttX RTOS environment
- CMake and GNU Make build support
- Kconfig-driven firmware configuration
- LittleFS and ROM filesystem support
- Camera and payload application configuration
- Embedded C source for drivers and platform functionality
- Saved board configuration examples

## Technologies Used

- C
- CMake
- GNU Make
- Apache NuttX RTOS
- Kconfig
- LittleFS
- ROMFS
- Embedded RTOS development tools

## Installation

### Prerequisites

- Linux development environment
- Git
- GNU Make
- CMake
- An appropriate cross-compilation toolchain
- NuttX build dependencies

### Clone the Repository

```bash
git clone https://github.com/slippers2sat/CAMERA.git
cd CAMERA
```

### Configure and Build

Select a target board and configuration supported by NuttX:

```bash
tools/configure.sh <board>:<configuration>
make menuconfig
make
```

Saved configuration examples include:

- `camera littlefs.config`
- `config2-24_12_!2`
- `epdm working.config`

## Usage

Configure the target board and build the firmware:

```bash
make menuconfig
make
```

Flash the generated firmware using the method supported by the selected board configuration. The available shell commands and applications depend on the options enabled through Kconfig.

## Project Structure

```text
.
├── CMakeLists.txt          # CMake build configuration
├── Kconfig                 # NuttX feature configuration
├── Makefile                # Top-level build entry point
├── etc_romfs.c             # ROM filesystem source
├── AUTHORS                 # Project authors
├── CONTRIBUTING.md         # Contribution guidelines
├── INVIOLABLES.md          # Development requirements
├── LICENSE                 # MIT license
├── NOTICE                  # Third-party notices
├── ReleaseNotes            # Release notes
└── *.config                # Saved board configurations
```

## Contributing

Contributions are welcome. Please review `CONTRIBUTING.md` and follow the NuttX C coding conventions.

To contribute:

1. Fork the repository.
2. Create a focused feature branch.
3. Document new board, hardware, or Kconfig options.
4. Build and test the firmware on the target hardware.
5. Submit a pull request with configuration and test details.

## License

This project is open source and released under the MIT License.

See the [LICENSE](./LICENSE) file for details.

## Acknowledgements

- Apache NuttX and its contributors
- Antarikchya Pratisthan Nepal
- CAMERA project contributors
- NuttX board and application contributors