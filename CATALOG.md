# OpenCore and macOS catalog

[Guides](#project-index) · [Kexts](#kext-archive) · [Software](#software-downloads) · [Compatibility](#project-notes) · [Updates](#recent-updates)

> **Credit belongs to the original creators.** Start with the [author and source directory](https://github.com/kaoskinkae/kaoskinkae/blob/main/CREDITS.md). See [source matches and license notices](https://github.com/kaoskinkae/kaoskinkae/blob/main/SOURCES.md). Each guide identifies the developers, writers and community contributors behind the work.

[20 guides](#project-index) · [Kext history](#kext-archive) · [Changelog](https://github.com/kaoskinkae/kaoskinkae/blob/main/CHANGELOG.md) · [21 ZIP checksums](https://github.com/kaoskinkae/kaoskinkae/blob/main/CHECKSUMS.md)

[Browse the guide catalog](https://kaoskinkae.github.io/) · [Kext catalog](https://kaoskinkae.github.io/#kexts) · [Package versions and SHA-256](https://github.com/kaoskinkae/kaoskinkae/blob/main/KEXTS.md)

[Compare five HDA drivers · benefits, drawbacks, EFI vs PKG and downloads](https://github.com/kaoskinkae/Hackintosh-Audio-Guide)

[Audio & Wi-Fi · laobamac and Daniel Maldonado](https://kaoskinkae.github.io/#creators) · [Verify a ZIP locally](https://kaoskinkae.github.io/verify.html)

**Start here** · [Identify your hardware](https://github.com/kaoskinkae/hackintosh-info) · [Map USB ports](https://github.com/kaoskinkae/USBInjectAll) · [Set up Intel Wi-Fi](https://github.com/kaoskinkae/Intel-AX210-on-Sonoma-Sequoia-Tahoe) · [Trace a display](https://github.com/kaoskinkae/Framebuffer-connector-type-Hex-value-Connection-type-Associated-monitor)

## Software downloads

**[Compare 16 EFI mounting tools](https://github.com/kaoskinkae/MagicEFIPlus/blob/main/COMPARISON.md)** · [MagicEFI Plus](https://github.com/kaoskinkae/MagicEFIPlus) · OpenCore workflows, Tahoe compatibility and the Finder Preboot warning · 8 languages

We prepared the Spanish translations for **MaciASL**, **PlistEdit Pro** and **IORegistryExplorer**. Each ZIP contains language resources or tools to use with the original software. These translations are independent community contributions. Each application remains subject to its original license.

| Program | Version | Original developer | Package | Download |
| --- | --- | --- | --- | --- |
| [MaciASL](https://github.com/kaoskinkae/MaciASL-Localization) | [1.6.5](https://github.com/kaoskinkae/MaciASL-Localization/releases/tag/es-1.6.5-r1) | phpdev32 and Acidanthera | Language pack | [ZIP](https://github.com/kaoskinkae/MaciASL-Localization/releases/download/es-1.6.5-r1/MaciASL-1.6.5.zip) |
| [PlistEdit Pro](https://github.com/kaoskinkae/PlistEdit-Pro) | [1.10](https://github.com/kaoskinkae/PlistEdit-Pro/releases/tag/es-1.10-r1) | Fat Cat Software | Language pack | [ZIP](https://github.com/kaoskinkae/PlistEdit-Pro/releases/download/es-1.10-r1/PlistEdit-Pro-1.10.zip) |
| [IORegistryExplorer](https://github.com/kaoskinkae/IORegistryExplorer) | [3.0.2-beta1](https://github.com/kaoskinkae/IORegistryExplorer/releases/tag/v3.0.2-beta1) | Apple | Local generator | [ZIP](https://github.com/kaoskinkae/IORegistryExplorer/releases/download/v3.0.2-beta1/IORegistryExplorer-3.0.2-beta1.zip) |
| [DiffMerge](https://github.com/kaoskinkae/DiffMerge) | [5.0.0-dev](https://github.com/kaoskinkae/DiffMerge/releases/tag/v5.0.0-dev) | SourceGear | Catalog, patch and plist helper | [ZIP](https://github.com/kaoskinkae/DiffMerge/releases/download/v5.0.0-dev/DiffMerge-5.0.0-dev.zip) |
| [ShowHide](https://github.com/kaoskinkae/ShowHide) | [1.0](https://github.com/kaoskinkae/ShowHide/releases/tag/v1.0) | JLRoman | Local generator | [ZIP](https://github.com/kaoskinkae/ShowHide/releases/download/v1.0/ShowHide-1.0.zip) |
| [Icnspack-Builder](https://github.com/kaoskinkae/Icnspack-Builder) | [1.0](https://github.com/kaoskinkae/Icnspack-Builder/releases/tag/v1.0) | chris1111 | Resources and build scripts | [ZIP](https://github.com/kaoskinkae/Icnspack-Builder/releases/download/v1.0/Icnspack-Builder-1.0.zip) |

<sub>We asked [Acidanthera (MaciASL)](https://github.com/acidanthera/MaciASL/pull/21) and [Fat Cat Software (PlistEdit Pro)](https://github.com/kaoskinkae/PlistEdit-Pro#official-inclusion) to include the Spanish translations in future official releases. We’re still awaiting both replies.</sub>

## Project notes

Six independent references with links to developers and archives.

- [IORegistryExplorer · Tahoe crashes, five archived packages and alternatives](https://github.com/kaoskinkae/IORegistryExplorer-Info)

- [SimpleHDA · HDA audio](https://github.com/kaoskinkae/SimpleHDA-Info) and [SimpleBCM · Broadcom Wi-Fi](https://github.com/kaoskinkae/SimpleBCM-Info) by [laobamac](https://github.com/laobamac)
- [HDAUniversal · Audio on macOS Tahoe](https://github.com/kaoskinkae/HDAUniversal-Info) by [Daniel Maldonado (MaLd0n)](https://github.com/MaLd0n)

- [NativeDisplayBrightness · Frozen brightness indicator on macOS Tahoe 26](https://github.com/kaoskinkae/NativeDisplayBrightness-Info)
- [RadeonSensor · RX 560 on Tahoe, GPU list and release history](https://github.com/kaoskinkae/RadeonSensor-Info)

## Kext archive

Each project lists the newest archived version first. Each history lists the version inside the bundle, the archived file date and the GitHub upload date.

| Project | Versions in this collection |
| --- | --- |
| [USBInjectAll](https://github.com/kaoskinkae/USBInjectAll#kext-history) | [v1.0.0](https://github.com/kaoskinkae/USBInjectAll/releases/tag/v1.0.0) → [v0.8.0](https://github.com/kaoskinkae/USBInjectAll/releases/tag/v0.8.0) → [v0.7.8](https://github.com/kaoskinkae/USBInjectAll/releases/tag/v0.7.8) → [v0.7.7](https://github.com/kaoskinkae/USBInjectAll/releases/tag/v0.7.7) → [v0.7.6](https://github.com/kaoskinkae/USBInjectAll/releases/tag/v0.7.6) → [v0.7.5](https://github.com/kaoskinkae/USBInjectAll/releases/tag/v0.7.5) |
| [AMFIPass](https://github.com/kaoskinkae/AMFIPass#kext-history) | [v1.4.1](https://github.com/kaoskinkae/AMFIPass/releases/tag/v1.4.1) → [v1.4.0](https://github.com/kaoskinkae/AMFIPass/releases/tag/v1.4.0) → [v1.3.1](https://github.com/kaoskinkae/AMFIPass/releases/tag/v1.3.1) |
| [GenericAHCIPort](https://github.com/kaoskinkae/GenericAHCIPort#kext-history) | [1.0.0](https://github.com/kaoskinkae/GenericAHCIPort/releases/tag/1.0.0) |

## Recent updates

- 2026-12-13 · [English system report and audio detection improvements](https://github.com/kaoskinkae/hackintosh-info/commit/6803c2e57b37dc964f5b5f66d0539fda28724a90)

- 2026-12-13 · [Map AMD Radeon display connectors](https://github.com/kaoskinkae/Framebuffer-connector-type-Hex-value-Connection-type-Associated-monitor/commit/e2c85d3b0b9f02bc6e80f355b57d49ce63544982)
- 2026-12-01 · [Carillon with a custom AIFF file](https://github.com/kaoskinkae/carillon-Sequoia-/commit/7a7675cb4ade4648f8080af15da506c46d1de8c5)
- 2026-12-01 · [Carillon with the Nicoswd executable](https://github.com/kaoskinkae/Hackintosh-Chime-Boot-Sound/commit/0268497d9a7f1c1b0e70193d501fedfa6827ebad)
- 2026-12-01 · [RX 560 pink tint over DVI](https://github.com/kaoskinkae/Pink-RX560-DVI-macOS-Tahoe/commit/0cc2b481417bf26edab94c228bf757783e5ac52e)
- 2026-12-01 · [Marvell SATA on the GA-Z77X-D3H](https://github.com/kaoskinkae/GenericAHCIPort/commit/a9929c105cd24987ec28ffd0f1dc3a6de96568b1)
- 2026-12-01 · [Customize the OpenCore boot picker](https://github.com/kaoskinkae/rename-OpenCore-/commit/bbebd1baa2239f4f0c511baf825c39ec4df42bea)

## Project index

[Kexts and USB](#kexts-and-usb) · [OpenCore and recovery](#opencore-and-recovery) · [Wireless networking](#wireless-networking) · [Graphics and displays](#graphics-and-displays) · [ACPI and power management](#acpi-and-power-management) · [Tools and startup audio](#tools-and-startup-audio)

Each topic starts with the most broadly useful guides. **Activity** links to the last commit before the December 13, 2026 documentation refresh, or a later code change. **Upload** links to the most recently uploaded release file, regardless of version. Dates use UTC.

### Kexts and USB

| Project | Activity | Upload |
| --- | --- | --- |
| [USBInjectAll and port discovery](https://github.com/kaoskinkae/USBInjectAll) | [2025-04-26](https://github.com/kaoskinkae/USBInjectAll/commit/5dd8670fa4500a93cd1c50c7e2472b9a17388835) | [2025-06-18](https://github.com/kaoskinkae/USBInjectAll/releases/tag/v1.0.0) |
| [AMFIPass version history](https://github.com/kaoskinkae/AMFIPass) | [2025-04-02](https://github.com/kaoskinkae/AMFIPass/commit/c1c35e03ca2dce00c46e24e718b23f8c19d005d2) | [2025-05-17](https://github.com/kaoskinkae/AMFIPass/releases/tag/v1.4.1) |
| [Marvell SATA on the GA-Z77X-D3H](https://github.com/kaoskinkae/GenericAHCIPort) | [2026-12-01](https://github.com/kaoskinkae/GenericAHCIPort/commit/a9929c105cd24987ec28ffd0f1dc3a6de96568b1) | [2025-04-19](https://github.com/kaoskinkae/GenericAHCIPort/releases/tag/1.0.0) |
| [Add kext repositories to Hackintool](https://github.com/kaoskinkae/hackintool-kexts) | [2025-04-25](https://github.com/kaoskinkae/hackintool-kexts/commit/35df7340a77502de2d4a48898d90f10c989e7e7e) | — |
| [Test EHCI routing on H81H](https://github.com/kaoskinkae/SSDT-EHCx_OFF.aml) | [2026-04-30](https://github.com/kaoskinkae/SSDT-EHCx_OFF.aml/commit/896f5825a492d4cdf5367b1e01132b88154c2313) | [2026-04-30](https://github.com/kaoskinkae/SSDT-EHCx_OFF.aml/releases/tag/v1.0) |

### OpenCore and recovery

| Project | Activity | Upload |
| --- | --- | --- |
| [FileVault unlock after a Tahoe upgrade](https://github.com/kaoskinkae/After-upgrading-to-macOS-Tahoe) | [2026-04-25](https://github.com/kaoskinkae/After-upgrading-to-macOS-Tahoe/commit/1099f75eb3d59df2025821e3c5a4a84471d69466) | [2026-04-25](https://github.com/kaoskinkae/After-upgrading-to-macOS-Tahoe/releases/tag/v1.1) |
| [Troubleshoot OCLP build mismatches](https://github.com/kaoskinkae/Fix-for-SystemVersion.plist-build-version-mismatch-) | [2026-04-28](https://github.com/kaoskinkae/Fix-for-SystemVersion.plist-build-version-mismatch-/commit/07f1c7ea1d7ed4cb6243680552344544f969bb70) | — |
| [Customize the OpenCore boot picker](https://github.com/kaoskinkae/rename-OpenCore-) | [2026-12-01](https://github.com/kaoskinkae/rename-OpenCore-/commit/bbebd1baa2239f4f0c511baf825c39ec4df42bea) | — |

### Wireless networking

| Project | Activity | Upload |
| --- | --- | --- |
| [Intel AX210 Wi-Fi and Bluetooth](https://github.com/kaoskinkae/Intel-AX210-on-Sonoma-Sequoia-Tahoe) | [2026-02-12](https://github.com/kaoskinkae/Intel-AX210-on-Sonoma-Sequoia-Tahoe/commit/2090de0be4f575869f066f0f9babbdce2e1ecee9) | — |
| [Intel Wireless 3165 on Tahoe](https://github.com/kaoskinkae/Enabling-Intel-Wireless-3165-Wi-Fi-Tahoe) | [2026-05-12](https://github.com/kaoskinkae/Enabling-Intel-Wireless-3165-Wi-Fi-Tahoe/commit/4fcbfa8735cf590d3cf962c230ac0538d678d042) | [2026-04-16](https://github.com/kaoskinkae/Enabling-Intel-Wireless-3165-Wi-Fi-Tahoe/releases/tag/v.1.0) |

### Graphics and displays

| Project | Activity | Upload |
| --- | --- | --- |
| [Map AMD Radeon display connectors](https://github.com/kaoskinkae/Framebuffer-connector-type-Hex-value-Connection-type-Associated-monitor) | [2026-12-13](https://github.com/kaoskinkae/Framebuffer-connector-type-Hex-value-Connection-type-Associated-monitor/commit/e2c85d3b0b9f02bc6e80f355b57d49ce63544982) | — |
| [RX 560 pink tint over DVI](https://github.com/kaoskinkae/Pink-RX560-DVI-macOS-Tahoe) | [2026-12-01](https://github.com/kaoskinkae/Pink-RX560-DVI-macOS-Tahoe/commit/0cc2b481417bf26edab94c228bf757783e5ac52e) | — |
| [Intel HD 530 connector data on Tahoe](https://github.com/kaoskinkae/Spoofing-an-HD-530-as-an-HD-630-on-Tahoe-best-method) | [2026-11-25](https://github.com/kaoskinkae/Spoofing-an-HD-530-as-an-HD-630-on-Tahoe-best-method/commit/d1d7a5953239c0726200a8cd8d2082d57a0cb1ba) | [2026-11-25](https://github.com/kaoskinkae/Spoofing-an-HD-530-as-an-HD-630-on-Tahoe-best-method/releases/tag/V1.0.0) |

### ACPI and power management

| Project | Activity | Upload |
| --- | --- | --- |
| [Diagnose instant wake on Haswell](https://github.com/kaoskinkae/rest-and-awakening) | [2025-05-18](https://github.com/kaoskinkae/rest-and-awakening/commit/129897e17893eeec2b1ca1643dbf2aae932f44ca) | — |
| [Label Intel PCI devices in IORegistry](https://github.com/kaoskinkae/8086) | [2025-04-24](https://github.com/kaoskinkae/8086/commit/3b7fe5dc4e0a585b71a54cd6d9fc8c4372203561) | [2025-04-24](https://github.com/kaoskinkae/8086/releases/tag/8086) |
| [Rename SAT0 or SAT1](https://github.com/kaoskinkae/SSDT-SATA) | [2025-04-24](https://github.com/kaoskinkae/SSDT-SATA/commit/696ddb458a92534f279132823244be3bace3ddbb) | [2025-04-24](https://github.com/kaoskinkae/SSDT-SATA/releases/tag/SSDT-SATA) |

### Tools and startup audio

| Project | Activity | Upload |
| --- | --- | --- |
| [Read a Hackintosh system report](https://github.com/kaoskinkae/hackintosh-info) | [2026-12-13](https://github.com/kaoskinkae/hackintosh-info/commit/6803c2e57b37dc964f5b5f66d0539fda28724a90) | [2025-05-08](https://github.com/kaoskinkae/hackintosh-info/releases/tag/1.2) |
| [Localize ESP Mounter Pro](https://github.com/kaoskinkae/ESP-Mounter-translate) | [2025-04-26](https://github.com/kaoskinkae/ESP-Mounter-translate/commit/10eac762c031e85362949b2f33b7b75bb7ae65d8) | — |
| [Carillon with a custom AIFF file](https://github.com/kaoskinkae/carillon-Sequoia-) | [2026-12-01](https://github.com/kaoskinkae/carillon-Sequoia-/commit/7a7675cb4ade4648f8080af15da506c46d1de8c5) | [2025-04-04](https://github.com/kaoskinkae/carillon-Sequoia-/releases/tag/1.0) |
| [Carillon with the Nicoswd executable](https://github.com/kaoskinkae/Hackintosh-Chime-Boot-Sound) | [2026-12-01](https://github.com/kaoskinkae/Hackintosh-Chime-Boot-Sound/commit/0268497d9a7f1c1b0e70193d501fedfa6827ebad) | [2025-04-17](https://github.com/kaoskinkae/Hackintosh-Chime-Boot-Sound/releases/tag/v1.1b) |

## Reporting a result

Include your motherboard, CPU, GPU, macOS build and OpenCore version. Describe what changed and how you tested it. Remove serial numbers, UUIDs and recovery keys from screenshots and logs before sharing.

## Download statistics

**Collection snapshot · 2026-12-13**  
GitHub recorded 6,527 downloads across 21 ZIP files at the time of review. [AMFIPass](https://github.com/kaoskinkae/AMFIPass) accounted for 4,865 and [USBInjectAll](https://github.com/kaoskinkae/USBInjectAll) for 1,384. These totals count file downloads, including repeat requests.
