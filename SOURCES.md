# Software sources and license notices

[Creator directory](./CREDITS.md) · [Release history](./CHANGELOG.md) · [File checksums](./CHECKSUMS.md)

This inventory covers the 20 guides and the 21 release ZIPs reviewed on 2026-12-13. Each entry describes the evidence available for that component. Please keep the original authors, notices and corresponding source links with any copies. A credit or a checksum alone does not establish redistribution permission.

## Notices in the repositories

| Work | Evidence | What to check before sharing |
| --- | --- | --- |
| [Intel AX210 guide](https://github.com/kaoskinkae/Intel-AX210-on-Sonoma-Sequoia-Tahoe) | [MIT notice](https://github.com/kaoskinkae/Intel-AX210-on-Sonoma-Sequoia-Tahoe/blob/main/LICENSE) © 2023 Emilio P Egido | Retain the copyright and permission notice. Check the linked drivers separately. |
| [USBInjectAll](https://github.com/kaoskinkae/USBInjectAll) | The repository includes [GPL v2 text](https://github.com/kaoskinkae/USBInjectAll/blob/main/License). The bundle credits RehabMan. The Tahoe release also credits CorpNewt. | Five matching releases and their tagged sources are listed [below](#usbinjectall-source-matches). The Tahoe build still needs a source match. |
| [SSDT-SATA](https://github.com/kaoskinkae/SSDT-SATA) | The file named [License](https://github.com/kaoskinkae/SSDT-SATA/blob/main/License) acknowledges Dortania. The ZIP includes both DSL and AML. | The acknowledgment contains no license terms. Confirm the source and terms for this adaptation. |

## USBInjectAll source matches

For each version below, the executable, `Info.plist` and `CodeResources` have matching SHA-256 hashes in both packages. For Sniki, the match is the **Release** build. The Debug executable differs. The linked C++ files retain **RehabMan’s** copyright and specify GPL version 2 or later.

| Version | Matching upstream package | Tagged source | License header |
| --- | --- | --- | --- |
| 0.7.5 | [Sniki release](https://github.com/Sniki/OS-X-USB-Inject-All/releases/tag/v0.7.5) | [Source tree](https://github.com/Sniki/OS-X-USB-Inject-All/tree/v0.7.5) | [USBInjectAll.cpp](https://github.com/Sniki/OS-X-USB-Inject-All/blob/v0.7.5/USBInjectAll/USBInjectAll.cpp) |
| 0.7.6 | [daliansky release](https://github.com/daliansky/OS-X-USB-Inject-All/releases/tag/v0.7.6) | [Source tree](https://github.com/daliansky/OS-X-USB-Inject-All/tree/v0.7.6) | [USBInjectAll.cpp](https://github.com/daliansky/OS-X-USB-Inject-All/blob/v0.7.6/USBInjectAll/USBInjectAll.cpp) |
| 0.7.7 | [daliansky release](https://github.com/daliansky/OS-X-USB-Inject-All/releases/tag/v0.7.7) | [Source tree](https://github.com/daliansky/OS-X-USB-Inject-All/tree/v0.7.7) | [USBInjectAll.cpp](https://github.com/daliansky/OS-X-USB-Inject-All/blob/v0.7.7/USBInjectAll/USBInjectAll.cpp) |
| 0.7.8 | [daliansky release](https://github.com/daliansky/OS-X-USB-Inject-All/releases/tag/v0.7.8) | [Source tree](https://github.com/daliansky/OS-X-USB-Inject-All/tree/v0.7.8) | [USBInjectAll.cpp](https://github.com/daliansky/OS-X-USB-Inject-All/blob/v0.7.8/USBInjectAll/USBInjectAll.cpp) |
| 0.8.0 | [daliansky release](https://github.com/daliansky/OS-X-USB-Inject-All/releases/tag/v0.8.0) | [Source tree](https://github.com/daliansky/OS-X-USB-Inject-All/tree/v0.8.0) | [USBInjectAll.cpp](https://github.com/daliansky/OS-X-USB-Inject-All/blob/v0.8.0/USBInjectAll/USBInjectAll.cpp) |

The comparisons establish matching packaged files. No reproducible build was performed. For **1.0.0**, the precise source revision for the Tahoe package and its companion `XHCI-unsupported.kext` remains unverified.

## Other release files

| Package | Attribution and scope | Outstanding evidence |
| --- | --- | --- |
| AMFIPass (3 builds) | Dhinak G., as credited in each bundle | Terms covering redistribution of the individual binaries |
| GenericAHCIPort | theracermaster, identified in the bundle metadata | Original version 1.0.0 distribution terms |
| Carillon executable | Nicoswd | License covering the executable and daemon configuration |
| Carillon AIFF package | Sound file and a launch daemon configuration, separate from the Nicoswd package | Origin and reuse terms of the audio recording and configuration |
| Intel Wireless 3165 | KGP EFI examples and a separate RP05 table. See the [full credits](https://github.com/kaoskinkae/Enabling-Intel-Wireless-3165-Wi-Fi-Tahoe#credits). | Check licenses component by component. The license inside AppleBCMWLANCompanion.kext does not document terms for the whole EFI collection. |
| APFS driver | The guide references [Acidanthera’s driver directory](https://github.com/acidanthera/OcBinaryData/tree/master/Drivers). | Verify the provenance and distribution terms of this exact binary. |
| SSDT-8086, SSDT-EHCx_OFF and HD 530 configuration | Three hardware-specific examples | Confirm the origin and license of each table or configuration separately. |
| System report (2 releases) | Kaoskinkae for Hackintosh España. Keep the VDA Decoder credits in the scripts. | The author can specify reuse terms for original code after checking third-party contributions. |

The remaining guides have no ZIP releases in this inventory. Check the original source for each linked utility, excerpt and image. No collection-wide license has been assigned.

## Verification references

- [GitHub guidance on repository licensing](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
- [GNU GPL version 2, including source distribution options in section 3](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html#section3)
- [MIT license text](https://opensource.org/license/mit)

To suggest a correction, include the project, release tag and a public link to the original creator’s notice. Please omit private correspondence and personal identifiers.
