# Kext sources · kaoskinkae

**Credit goes to the developers linked below.** These links open their own release pages. The comparison uses the versions recorded in the [KGP reference EFI](https://github.com/kaoskinkae/Enabling-Intel-Wireless-3165-Wi-Fi-Tahoe/releases/tag/v1.1.5) and stable releases checked on 2026-12-13. A higher version does not establish compatibility with your hardware or macOS build.

| Kext | KGP EFI 1.1.5 | Newer stable release | Published |
| --- | --- | --- | --- |
| AppleALC | 1.9.7 | [1.9.8 · acidanthera](https://github.com/acidanthera/AppleALC/releases/tag/1.9.8) | 2026-09-27 |
| WhateverGreen | 1.7.0 | [1.7.1 · acidanthera](https://github.com/acidanthera/WhateverGreen/releases/tag/1.7.1) | 2026-09-27 |
| VirtualSMC | 1.3.7 | [1.3.8 · acidanthera](https://github.com/acidanthera/VirtualSMC/releases/tag/1.3.8) | 2026-09-27 |
| IntelLucy | 1.1.5 | [v.1.1.6 · Mieze](https://github.com/Mieze/IntelLucy/releases/tag/v.1.1.6) | 2026-05-02 |

VirtualSMC includes SMCProcessor and SMCSuperIO. Compare those plugins together. The archive reports higher versions than the stable release pages for **CryptexFixup** (1.0.6 vs 1.0.5), **RTCMemoryFixup** (1.0.8 vs 1.0.7) and **IntelBluetoothFirmware / IntelBTPatcher** (2.5.0 vs 2.4.0). Check the build origin before changing them.

## Audio and Wi-Fi · Original developers

These entries are informational. The creators publish their own files, requirements and support information.

| Project | Developer | Contribution |
| --- | --- | --- |
| [SimpleHDA](https://github.com/laobamac/SimpleHDA) | [laobamac](https://github.com/laobamac) | HDA audio for macOS Tahoe and later, with AppleALC layouts and a generic VoodooHDA backend. [Component credits](https://github.com/laobamac/SimpleHDA/blob/main/NOTICE.md) |
| [SimpleBCM](https://github.com/laobamac/SimpleBCM) | [laobamac](https://github.com/laobamac) | Broadcom Wi-Fi integration through OpenCore. The project acknowledges wireless archives from OpenCore Legacy Patcher. [Component credits](https://github.com/laobamac/SimpleBCM/blob/main/NOTICE.md) |
| [HDAUniversal](https://olarila.com/topic/46593-hdauniversal-applehda-like-audio-kext-for-macos-tahoe-and-hackintosh-systems/) | [Daniel Maldonado (MaLd0n)](https://github.com/MaLd0n) · [Olarila](https://olarila.com/profile/2-mald0n/) | Independent audio driver for Tahoe. Daniel acknowledges AppleALC, VoodooHDA and the community’s hardware testing. [Olarila file index](https://olarila.com/files/?dir=macOS-Applications/HDA-Universal) |

## Stable packages reviewed

### [acidanthera/Lilu · 1.7.2](https://github.com/acidanthera/Lilu/releases/tag/1.7.2)

- `Lilu-1.7.2-RELEASE.zip` · Lilu
  
  SHA-256 `53967d7dcfaab01023a33df2e969a89522f13d6654a6a56ac4711b62dabf3ab8`

### [acidanthera/WhateverGreen · 1.7.1](https://github.com/acidanthera/WhateverGreen/releases/tag/1.7.1)

- `WhateverGreen-1.7.1-RELEASE.zip` · WhateverGreen
  
  SHA-256 `1bfdd2d40290ecce237606db121cbc01d7041179f03394bd59660a2ed52e5c95`

### [acidanthera/AppleALC · 1.9.8](https://github.com/acidanthera/AppleALC/releases/tag/1.9.8)

- `AppleALC-1.9.8-RELEASE.zip` · AppleALC, AppleALCU
  
  SHA-256 `d4d36cd2da7863cf7cbfcb0892d45c08457f4f4ddd065a073dd010e46bd63bcb`

### [acidanthera/BrcmPatchRAM · 2.7.2](https://github.com/acidanthera/BrcmPatchRAM/releases/tag/2.7.2)

- `BrcmPatchRAM-2.7.2-RELEASE.zip` · BlueToolFixup, BrcmBluetoothInjector, BrcmBluetoothInjectorLegacy, BrcmFirmwareData, BrcmFirmwareRepo, BrcmNonPatchRAM, BrcmNonPatchRAM2, BrcmPatchRAM, BrcmPatchRAM2, BrcmPatchRAM3
  
  SHA-256 `e1c1c55347526d031a8ae2fdd1f52efa3019161e497fb38e1cfa809752f8af21`

### [acidanthera/VirtualSMC · 1.3.8](https://github.com/acidanthera/VirtualSMC/releases/tag/1.3.8)

- `VirtualSMC-1.3.8-RELEASE.zip` · SMCDellSensors, SMCSuperIO, SMCBatteryManager, SMCProcessor, VirtualSMC, SMCLightSensor
  
  SHA-256 `2e29a8aaf91b4eb0bcdf5913ed17e70f5cf76531122acd4132eff7813a54de8b`

### [acidanthera/RestrictEvents · 1.1.6](https://github.com/acidanthera/RestrictEvents/releases/tag/1.1.6)

- `RestrictEvents-1.1.6-RELEASE.zip` · RestrictEvents
  
  SHA-256 `98170dfae195ddd28b5d95e3f040125a13ca783bcb9bd1e5b8c588e217b14ee6`

### [OpenIntelWireless/IntelBluetoothFirmware · v2.4.0](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/releases/tag/v2.4.0)

- `IntelBluetooth-v2.4.0.zip` · IntelBluetoothFirmware, IntelBluetoothInjector, IntelBTPatcher
  
  SHA-256 `78418daa11f620012fc53ba68cbd643c2642a45f2f96c594fd01aaf2bc68fe2b`

[RadeonSensor authors, RX 560 report, GPU compatibility and release history](https://github.com/kaoskinkae/hackintool-kexts/blob/main/RadeonSensor.md)

### [ChefKissInc/SMCRadeonSensors · 2.4.0](https://git.chefkiss.dev/AppleHax/SMCRadeonSensors/releases/tag/2.4.0)

- `SMCRadeonSensors-2.4.0-RELEASE.zip` · SMCRadeonSensors · successor project
  
  SHA-256 `9a6fd44185b2f51f0c91981c28dd4372a53fef64164dd1e4790c42cf39a97da0`

### [aluveitie/RadeonSensor · 0.3.3](https://github.com/aluveitie/RadeonSensor/releases/tag/0.3.3)

- `RadeonSensor-0.3.3.zip` · RadeonSensor, SMCRadeonGPU
  
  SHA-256 `e32a989772250149e9225b8ac8eccdf0af98927d6e6a880a768fe5f9ee120a1d`

### [USBToolBox/kext · 1.2.0](https://github.com/USBToolBox/kext/releases/tag/1.2.0)

- `USBToolBox-1.2.0-RELEASE.zip` · USBToolBox, UTBDefault
  
  SHA-256 `c315a3a5acfd496dd97d0d19b4fbd1d487103d2fd541c5651583d4c9cebcfe07`

### [daliansky/OS-X-USB-Inject-All · v0.8.1](https://github.com/daliansky/OS-X-USB-Inject-All/releases/tag/v0.8.1)

- `USBInjectAll_v0.8.1.zip` · USBInjectAll
  
  SHA-256 `acdf9dad176d67349365883650b768d13ba988aa16a0661c790f920cc93f2e96`
- `XHCI-unsupported.zip` · XHCI-unsupported
  
  SHA-256 `e4492975e24c60ec4ea107a207a2ec7199a1efca4b843b45967eb5157a0638e7`

### [Sniki/OS-X-USB-Inject-All · v0.7.6](https://github.com/Sniki/OS-X-USB-Inject-All/releases/tag/v0.7.6)

- `USBInjectAll-0.7.6-RELEASE.zip` · USBInjectAll
  
  SHA-256 `ed6a1eb08df6ccd049848c08856c414dd7b8757eb4d16267e885f9d672c921bd`

### [acidanthera/CpuTscSync · 1.1.2](https://github.com/acidanthera/CpuTscSync/releases/tag/1.1.2)

- `CpuTscSync-1.1.2-RELEASE.zip` · CpuTscSync
  
  SHA-256 `bc289f780c52015ae788827b3db8e6c2ab9f512992b3a157a4a5c15df1eb4ed3`

### [acidanthera/CryptexFixup · 1.0.5](https://github.com/acidanthera/CryptexFixup/releases/tag/1.0.5)

- `CryptexFixup-1.0.5-RELEASE.zip` · CryptexFixup
  
  SHA-256 `25041d94a0fe9a0261caf0ba89b36dfcb21682bf3c697a34bcaddc839576ab30`

### [acidanthera/HibernationFixup · 1.5.4](https://github.com/acidanthera/HibernationFixup/releases/tag/1.5.4)

- `HibernationFixup-1.5.4-RELEASE.zip` · HibernationFixup
  
  SHA-256 `89f50c5118e664d981d36b8f2b61e02c91ee6f33a7dfb089be890a4231e3b8ae`

### [acidanthera/RTCMemoryFixup · 1.0.7](https://github.com/acidanthera/RTCMemoryFixup/releases/tag/1.0.7)

- `RTCMemoryFixup-1.0.7-RELEASE.zip` · RTCMemoryFixup
  
  SHA-256 `defcf370970ec8cdce59c607d9ec95b10f730012c3fce05076eae9dfb387e94a`

### [OpenIntelWireless/itlwm · v2.3.0](https://github.com/OpenIntelWireless/itlwm/releases/tag/v2.3.0)

- `AirportItlwm_v2.3.0_stable_Sonoma14.0.kext.zip` · AirportItlwm
  
  SHA-256 `d795fc5844e9126f4327c4be5ceae9297ebf8a0977377a28c4a24346643609bb`
- `AirportItlwm_v2.3.0_stable_Sonoma14.4.kext.zip` · AirportItlwm
  
  SHA-256 `7ef12a8037eb9bc795828c348f4fa0728b8ade57aa0984b037816ef91c2d5119`
- `itlwm_v2.3.0_stable.kext.zip` · itlwm
  
  SHA-256 `31ed2e5b4bca92645bfab0a397a1f50212c72a04ea15591c061fe74233e4f82b`

### [Mieze/IntelLucy · v.1.1.6](https://github.com/Mieze/IntelLucy/releases/tag/v.1.1.6)

- `IntelLucy-V1.1.6.zip` · IntelLucy
  
  SHA-256 `c3ea7fdecc04be2f1f33124526a16b0247b783d4a15013b2d157b0c02cef5de2`

The checksums identify the specific upstream downloads reviewed. For itlwm the comparison covers the standalone driver and two Sonoma builds. Select the appropriate build for your system. For the historical USBInjectAll packages see [source matches](./SOURCES.md#usbinjectall-source-matches).

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
