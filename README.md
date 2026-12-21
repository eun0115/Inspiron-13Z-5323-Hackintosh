# Dell Inspiron 13Z 5323 Hackintosh

An OpenCore EFI configuration for the Dell Inspiron 13Z 5323,

## Hardware Specifications

| Component | Specification |
|---|---|
| Model | Dell Inspiron 13Z 5323 |
| Processor | Intel Core i3-3217U |
| Architecture | Ivy Bridge |
| Graphics | Intel HD Graphics 4000 |
| RAM | 16GB DDR3 |
| Storage | 120GB SATA SSD |
| Wi-Fi | Intel Centrino Wireless-N 2230 |
| Ethernet | Qualcomm AR8162 |
| Audio | Cirrus Logic |
| Touchpad | Alps |
| BIOS | A18 |

## macOS Compatibility

| macOS Version | Status |
|---|---|
| macOS Catalina | Untested |
| macOS Big Sur | Untested |
| macOS Monterey | Untested |
| macOS Ventura | Untested |
| macOS Sonoma | Untested |
| macOS Sequoia | Boots successfully |

## Hardware Compatibility

### Legend

- ✅ Working
- ❌ Not Working
- ⚠️ Partially Working
- 🔄 In Progress
- ❓ Untested

### Processor and Graphics

| Component | Status | Remarks |
|---|---|---|
| CPU | ✅ | Detected |
| Intel HD 4000 | ⚠️ | Requires OCLP root patches on Sequoia |
| Graphics Acceleration | ⚠️ | Legacy graphics support |
| Internal Display | ✅ | Working |
| Brightness Control | ❓ | Needs testing |
| HDMI Output | ❓ | Needs testing |
| CPU Power Management | 🔄 | Under investigation |

### Connectivity

| Component | Status | Remarks |
|---|---|---|
| Ethernet | ✅ | Working |
| Wi-Fi | ❌ | Centrino N-2230 cannot enable Wi-Fi |
| Bluetooth | ❌ | Bootloops when enabled |
| AirDrop | ❓ | Needs testing |

### Audio

| Component | Status | Remarks |
|---|---|---|
| Internal Speakers | ❓ | Needs testing |
| Headphone Jack | ❓ | Needs testing |
| Internal Microphone | ❓ | Needs testing |

### Peripherals

| Component | Status | Remarks |
|---|---|---|
| Keyboard | ✅ | Works OOTB |
| Alps Touchpad | ✅ | Needs tweaking |
| USB 2.0 | ✅ | Working |
| USB 3.0 | ✅ | Working |
| Webcam | ❓ | Needs testing |
| SD Card Reader | ❓ | Needs testing |

### Power Management

| Component | Status | Remarks |
|---|---|---|
| Battery Indicator | ✅ | Accurate |
| Sleep | ✅ | Working |
| Wake | ⚠️ | Need Power Button to wake |
| Shutdown | ✅ | Working |
| Restart | ✅ | Working |

## Known Issues

- Intel Centrino Wireless-N 2230 Wi-Fi cannot be enabled.
- Intel HD 4000 requires legacy graphics patches on macOS Sequoia.
- Hardware compatibility testing is still ongoing.

## Credits

- [Acidanthera](https://github.com/acidanthera)
- [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher)
- [Dortania](https://dortania.github.io/)
- [serdeliuk](https://github.com/serdeliuk/13z-5323-hackint0sh)
- [OpCore-Simplify](https://github.com/lzhoang2801/OpCore-Simplify)

## Disclaimer

This project is intended for educational and experimental purposes.
This EFI is configured for the Dell Inspiron 13Z 5323 and may require adjustments depending on your hardware configuration.
Always back up your data and existing EFI before making changes.
