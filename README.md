# Dell Inspiron 13Z 5323 Hackintosh

An OpenCore EFI configuration for the **Dell Inspiron 13Z 5323** (macOS-only setup, tested on **macOS Sequoia**).

## Hardware Specifications

| Component | Specification |
|---|---|
| Model | Dell Inspiron 13Z 5323 |
| Processor | Intel Core i3-3217U (Ivy Bridge, 2C/4T, 1.8 GHz) |
| Chipset | Intel HM77 |
| Graphics | Intel HD Graphics 4000 (`8086:0166`, 1366x768) |
| RAM | 16GB DDR3 |
| Storage | Transcend TS120GSSD220S 120GB SATA SSD |
| Wi-Fi | Intel Centrino Wireless-N 2230 (`8086:0887`) |
| Bluetooth | Intel Centrino Bluetooth (`8087:07DA`) |
| Ethernet | Qualcomm Atheros AR8162 (`1969:1090`) |
| Audio | Cirrus Logic CS4213 (`1013:4213`, layout-id `28`) |
| Touchpad | ALPS V5 Dolphin PS/2 (`DLL055B`) |
| BIOS | A18 (UEFI, Secure Boot Disabled) |

## macOS Compatibility
- **macOS Sequoia (15.x)** — requires OpenCore Legacy Patcher (**OCLP** / **OCLP-X**) post-install root patches for Intel HD 4000 graphics acceleration.

## Hardware Compatibility

### Legend

- ✅ Working
- ❌ Not Working / Unsupported
- ⚠️ Partially Working / Requires Post-Install Step
- ❓ Untested

### Processor and Graphics

| Component | Status | Remarks |
|---|---|---|
| CPU | ✅ | Detected |
| Intel HD 4000 | ⚠️ | Working with OCLP / OCLP-X Post-Install Root Patches |
| Graphics Acceleration | ⚠️ | Metal 2 (1536 MB VRAM), OCLP / OCLP-X Root Patches required |
| Internal Display | ✅ | Working (`1366x768`) |
| Brightness Control | ✅ | Working natively via F4/F5 (`SSDT-PNLF.aml` + `SSDT-FNKEYS.aml` replacing `EC0._Q80/_Q81` → `PS2K` `0x0406`/`0x0405` and restoring Dell CMOS `BRGA`/`BRGD` so BIOS never goes dim) |
| HDMI Output | ✅ | Working (video + audio via Intel HD 4000 / `VoodooHDA_BL.kext` Codec #3) |
| CPU Power Management | ✅ | Custom `SSDT-PM.aml` (`\_PR.CPU0`..`CPU3`, 800–1800 MHz) + `AppleIntelCPUPowerManagement` + `ASPP-Override.kext` (`ACPI_SMC_PlatformPlugin` with `MacBookAir4,2` 17W ULV CPU/GPU stepper & `ringFreqTables`, fixes 800 MHz Sequoia lock and enables `C7` idle + PCIe ASPM) |

### Connectivity

| Component | Status | Remarks |
|---|---|---|
| Ethernet | ✅ | Working (`AtherosE2200Ethernet.kext`, marked `built-in` as `en0` with synced SMBIOS `ROM` for iServices) |
| Wi-Fi | ✅ | Working **natively** via `ForbiddenItlwm.kext` (`0.8.0-alpha.2`, Sequoia native on stock `IO80211Family`/`IOSkywalkFamily` — no HeliPort or OCLP Wi-Fi root patches needed; includes OpenCore `Kernel -> Patch` keeping BSD MAC synced with `iwn-2030` hardware + `-itlawdloff -itlwmrfkillpower`) |
| Bluetooth | ✅ | Working including Bluetooth A2DP audio (`BlueToolFixup.kext` v2.7.2 + `-btlfxboardid -btlfxallowanyaddr` for CSR-based Intel Centrino `8087:07DA` on internal USB `EHC1/PRT1`) |
| AirDrop | ❌ | Not supported on Intel Centrino Wireless-N 2230 (`iwn` 2.4 GHz card) |

### Audio

| Component | Status | Remarks |
|---|---|---|
| Internal Speakers | ✅ | Working (`VoodooHDA_BL.kext` v3.7.1 with CS4213 `NodesToPatch` + `layout-id = 28` for EAPD verb) |
| Headphone Jack | ✅ | Working (auto-switches with internal speakers via shared DAC `nid=2`) |
| Internal Microphone | ✅ | Working (`VoodooHDA_BL.kext` v3.7.1 via stereo digital mic `nid=8` + external mic `nid=6` on ADC `nid=3`, `iGain=90`) |
| HDMI Audio | ✅ | Working (`VoodooHDA_BL.kext` v3.7.1 Intel HDMI Codec #3 `8086:2806`) |

### Peripherals

| Component | Status | Remarks |
|---|---|---|
| Keyboard | ✅ | Working (`VoodooPS2Keyboard.kext` — F4/F5 brightness, F8–F10 media playback, F11/F12 volume; F2 Wi-Fi RF-kill hotkey disabled via `SSDT-FNKEYS.aml` + `e008=0` to prevent accidental radio lockouts) |
| ALPS V5 Touchpad | ✅ | Working natively via `VoodooPS2Trackpad.kext` 2.3.8 + `VoodooInput.kext` 1.1.7 (cursor, two-finger scrolling, tap-to-click, right-click; `VoodooPS2Mouse.kext` disabled so its `0xE9` probe doesn't break Dolphin V5's double-`0xEA` absolute-mode knock, plus OpenCore `Kernel -> Patch` fixes for physical scaling and quick-tap frame drops) |
| USB 2.0 / USB 3.0 | ✅ | Fully mapped with hardware-specific `UTBMap.kext` (`EHC1`, `EHC2`, `XHC`) |
| Webcam | ✅ | Working (mapped on internal USB `EHC2/PRT1`) |
| SD Card Reader | ✅ | Working as native Built-in SD Card Reader (`RealtekCardReader.kext` v0.9.8 + `RealtekCardReaderFriend.kext` v1.0.5 + `-iosd3v3 -rtsxnopm` for Realtek RTS5129 `0BDA:0129`) |

### Power Management

| Component | Status | Remarks |
|---|---|---|
| Battery Indicator | ✅ | Accurate (`SMCBatteryManager.kext` + `ECEnabler.kext`) |
| Sleep | ✅ | Working (full S3 sleep with pulsing power LED; takes ~15s `darkwakelinger` on AC after disabling `powernap`/`womp`) |
| Wake | ✅ | Working via Power Button, opening lid (`LID0`), or external USB (Dell EC does not wire S3 wake to built-in PS/2 keyboard/touchpad) |
| Shutdown | ✅ | Working |
| Restart | ✅ | Working |

## Post-Install Notes

1. **Graphics Acceleration**: Run **OCLP** / **OCLP-X** → **Post-Install Root Patch** → **Start Root Patching** and reboot. *(Do **not** use "Build and Install OpenCore" — keep this custom EFI.)*
2. **Wi-Fi**: Works natively in macOS Sequoia's menu bar and System Settings via `ForbiddenItlwm.kext` (no HeliPort required). Make sure Dell's hardware Wi-Fi kill switch (`Fn + F2`) is toggled ON. `PowerTimeoutKernelPanic` is disabled so Sequoia's Skywalk `netagent` remains enabled.
3. **Sleep Tuning**: Run once in Terminal (disables DarkWake / `powernap` so real S3 sleep engages cleanly):
   ```bash
   sudo pmset -a powernap 0 womp 0 hibernatemode 0 standby 0 autopoweroff 0 proximitywake 0 tcpkeepalive 0 ttyskeepawake 0
   ```
4. **SATA SSD Performance**: `SetApfsTrimTimeout` is set to `0` and `ThirdPartyDrives` to `false` to prevent macOS APFS TRIM stalls on the DRAM-less Transcend SATA SSD.
5. **Thermal / GPU Optimization (Recommended on HD 4000)**: Enable **System Settings → Accessibility → Display → Reduce transparency** and use a static wallpaper to cut `WindowServer` / Intel HD 4000 load on Sequoia. You can monitor live CPU temperatures from `SMCProcessor.kext` with [Stats](https://github.com/exelban/stats).

## Removed / Disabled Components

The following unused or incompatible components were removed from this EFI to improve boot speed and stability:

- **`AppleALC.kext`**: Replaced with `VoodooHDA_BL.kext` v3.7.1 (with `AppleHDAController` disabled in `Kernel -> Block` and custom `NodesToPatch` for `nid=4`/`nid=5`/`nid=6`/`nid=8` so Speakers/Headphones share DAC `nid=2` and Internal Digital Mic/External Mic share ADC `nid=3`), as AppleALC's legacy CS4213 binary patches fail against Sequoia 15.6's `AppleHDA 600.2`.
- **`itlwm.kext`, legacy `AirportItlwm.kext`, `IOSkywalkFamily.kext`, `IO80211FamilyLegacy.kext`, and `IOSkywalkFamily` Kernel Block**: Replaced with native Sequoia **`ForbiddenItlwm.kext` (`0.8.0-alpha.2`)**, which runs directly on stock macOS Sequoia `IO80211Family` + `IOSkywalkFamily` without OCLP Modern Wireless root patches or HeliPort. Includes a targeted `Kernel -> Patch` on `AirportItlwm::setHardwareAddress` so macOS Sequoia's MAC randomization cannot desync BSD `en4` from the `iwn-2030` hardware RX filter.
- **`VoodooI2C.kext` (`VoodooI2CServices`, `VoodooGPIO`, `VoodooInput`), `AlpsHID.kext`, and `-vi2c-force-polling`**: Removed because the Inspiron 13Z 5323 uses a PS/2 touchpad (`DLL055B`), not I2C.
- **`VoodooPS2Mouse.kext`**: Removed because `ApplePS2Mouse::probe()` (score `100`) runs after `ApplePS2ALPSGlidePoint::probe()` (score `1500`) and sends `0xE9`, breaking the ALPS V5 Dolphin `0xEA, 0xEA, 0xF3 0x64, 0xF3 0x28` absolute-mode knock. Removing it keeps native ALPS V5 multitouch working via `VoodooPS2Trackpad.kext` + `VoodooInput.kext`.
- **`BrightnessKeys.kext`**: Removed because `SSDT-FNKEYS.aml` handles F4/F5 directly via `EC0._Q80`/`_Q81` → `Notify(PS2K, 0x0405/0x0406)` (and restores CMOS `BRGA`/`BRGD`), making `BrightnessKeys.kext` redundant.
- **`SMCDellSensors.kext`, `SMCLightSensor.kext`, and `SMCSuperIO.kext`**: Removed (`SMCDellSensors` causes Dell SMM boot stalls, `SMCSuperIO` is desktop-only, and this laptop has no ambient light sensor).
- **`UTBDefault.kext`**: Replaced with a hardware-specific `UTBMap.kext` mapped on this machine.

## Known Issues

- Intel HD 4000 requires OCLP / OCLP-X root patches on macOS Sequoia (re-run Post-Install Root Patch after macOS updates).
- AirDrop is not supported on the Intel Centrino Wireless-N 2230 (2.4 GHz `iwn` card).
- ALPS V5 Dolphin hardware is semi-MT (`INPUT_PROP_SEMI_MT`), so 1-finger tracking, tap-to-click, and 2-finger scrolling work natively, while continuous 3+ finger pinch/swipe precision is hardware-limited.

## Credits

- [Acidanthera](https://github.com/acidanthera)
- [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher) / [OCLP-X](https://github.com/JeoJay127/OCLP-X)
- [OpenIntelWireless](https://github.com/OpenIntelWireless) (`itlwm`) & [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) (native Sequoia Wi-Fi)
- [CloverHackyColor/VoodooHDA](https://github.com/CloverHackyColor/VoodooHDA) (`VoodooHDA_BL` v3.7.1)
- [0xFireWolf](https://github.com/0xFireWolf) (`RealtekCardReader` & `RealtekCardReaderFriend`)
- [USBToolBox](https://github.com/USBToolBox)
- [Dortania](https://dortania.github.io/)
- [serdeliuk](https://github.com/serdeliuk/13z-5323-hackint0sh)
- [OpCore-Simplify](https://github.com/lzhoang2801/OpCore-Simplify)

## Disclaimer

This project is intended for educational and experimental purposes.
This EFI is configured for the Dell Inspiron 13Z 5323 and may require adjustments depending on your hardware configuration.
Always back up your data and existing EFI before making changes.
