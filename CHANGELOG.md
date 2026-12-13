# Hackintosh España · Collection history

[Original authors and sources](./CREDITS.md) · [SHA-256 checksums](./CHECKSUMS.md)

## 2026-12-13 · Documentation and tools

- Added creator credits, package details and checksum links to all 21 release descriptions. The tags, publication dates and downloadable assets are unchanged.
- Matched five USBInjectAll builds to [Sniki and daliansky releases](./SOURCES.md#usbinjectall-source-matches). No two release ZIPs share the same SHA-256 digest.

- Added an [English system report](https://github.com/kaoskinkae/hackintosh-info/blob/main/hack-info.sh) and [fixture tests](https://github.com/kaoskinkae/hackintosh-info/blob/main/test.sh). Missing audio information no longer stops the report. The Spanish 1.2 ZIP is unchanged.
- Reviewed 58 AML entries representing 23 distinct tables. All 23 disassembled and recompiled with iASL 20200925 without errors or warnings. The SATA source reproduced the released AML byte for byte. Offline checks do not establish hardware compatibility.
- Documented the fixed register address in SSDT-EHCx_OFF, the RP05 and DTGP dependencies in the Intel 3165 example and the scope of the GPRW rename in the AX210 guide.
- Added social previews for all 20 guides. Release download counters cover every version in the corresponding repository.

- Added source credits at the top of each guide and preserved the original license files.
- Published a [read-only Radeon connector report](https://github.com/kaoskinkae/Framebuffer-connector-type-Hex-value-Connection-type-Associated-monitor/blob/main/radeon-ports.sh) and checked the six connector mappings with simulated input.
- Matched the Carillon audio path to the shipped launch daemon and corrected the SSDT-8086 download reference.
- Separated kext file dates from upload dates. Existing release archives remain unchanged.

## Release archive

Dates below record when each ZIP was uploaded to GitHub in UTC. They do not establish when the original developer built the software.

| Uploaded | Repository | Release | Archive |
| --- | --- | --- | --- |
| 2026-11-25 | Spoofing-an-HD-530-as-an-HD-630-on-Tahoe-best-method | [V1.0.0](https://github.com/kaoskinkae/Spoofing-an-HD-530-as-an-HD-630-on-Tahoe-best-method/releases/tag/V1.0.0) | `config.plist.zip` |
| 2026-04-30 | SSDT-EHCx_OFF.aml | [v1.0](https://github.com/kaoskinkae/SSDT-EHCx_OFF.aml/releases/tag/v1.0) | `SSDT-EHCx_OFF.aml.zip` |
| 2026-04-25 | After-upgrading-to-macOS-Tahoe | [v1.1](https://github.com/kaoskinkae/After-upgrading-to-macOS-Tahoe/releases/tag/v1.1) | `apfs_aligned.efi.zip` |
| 2026-04-16 | Enabling-Intel-Wireless-3165-Wi-Fi-Tahoe | [v.1.0](https://github.com/kaoskinkae/Enabling-Intel-Wireless-3165-Wi-Fi-Tahoe/releases/tag/v.1.0) | `SSDT-PCI0-RP05-ARPT.aml.zip` |
| 2026-04-15 | Enabling-Intel-Wireless-3165-Wi-Fi-Tahoe | [v1.1.5](https://github.com/kaoskinkae/Enabling-Intel-Wireless-3165-Wi-Fi-Tahoe/releases/tag/v1.1.5) | `EFI-KGP-public-v1.1.5.zip` |
| 2025-06-18 | USBInjectAll | [v1.0.0](https://github.com/kaoskinkae/USBInjectAll/releases/tag/v1.0.0) | `USBInjectAll2.kext.zip` |
| 2025-05-17 | USBInjectAll | [v0.8.0](https://github.com/kaoskinkae/USBInjectAll/releases/tag/v0.8.0) | `USBInjectAll.kext.zip` |
| 2025-05-17 | USBInjectAll | [v0.7.8](https://github.com/kaoskinkae/USBInjectAll/releases/tag/v0.7.8) | `USBInjectAll.kext.zip` |
| 2025-05-17 | USBInjectAll | [v0.7.7](https://github.com/kaoskinkae/USBInjectAll/releases/tag/v0.7.7) | `USBInjectAll.kext.zip` |
| 2025-05-17 | USBInjectAll | [v0.7.6](https://github.com/kaoskinkae/USBInjectAll/releases/tag/v0.7.6) | `USBInjectAll.zip` |
| 2025-05-17 | USBInjectAll | [v0.7.5](https://github.com/kaoskinkae/USBInjectAll/releases/tag/v0.7.5) | `USBInjectAll.kext.zip` |
| 2025-05-17 | AMFIPass | [v1.4.1](https://github.com/kaoskinkae/AMFIPass/releases/tag/v1.4.1) | `AMFIPass.kext.zip` |
| 2025-05-17 | AMFIPass | [v1.4.0](https://github.com/kaoskinkae/AMFIPass/releases/tag/v1.4.0) | `AMFIPass.kext.zip` |
| 2025-05-17 | AMFIPass | [v1.3.1](https://github.com/kaoskinkae/AMFIPass/releases/tag/v1.3.1) | `AMFIPass.kext.zip` |
| 2025-05-08 | hackintosh-info | [1.2](https://github.com/kaoskinkae/hackintosh-info/releases/tag/1.2) | `hack-info-kaoskinkae.command.zip` |
| 2025-05-07 | hackintosh-info | [1.0](https://github.com/kaoskinkae/hackintosh-info/releases/tag/1.0) | `hack-info-kaoskinkae.command.zip` |
| 2025-04-24 | SSDT-SATA | [SSDT-SATA](https://github.com/kaoskinkae/SSDT-SATA/releases/tag/SSDT-SATA) | `SSDT-SATA.zip` |
| 2025-04-24 | 8086 | [8086](https://github.com/kaoskinkae/8086/releases/tag/8086) | `SSDT-8086.aml.zip` |
| 2025-04-19 | GenericAHCIPort | [1.0.0](https://github.com/kaoskinkae/GenericAHCIPort/releases/tag/1.0.0) | `GenericAHCIPort.kext.zip` |
| 2025-04-17 | Hackintosh-Chime-Boot-Sound | [v1.1b](https://github.com/kaoskinkae/Hackintosh-Chime-Boot-Sound/releases/tag/v1.1b) | `nicoswd-Carillon.zip` |
| 2025-04-04 | carillon-Sequoia- | [1.0](https://github.com/kaoskinkae/carillon-Sequoia-/releases/tag/1.0) | `Carrilon.chime.zip` |

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
