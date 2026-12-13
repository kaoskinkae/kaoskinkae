# NativeDisplayBrightness · External monitors on macOS Tahoe

**[Bensge](https://github.com/Bensge)** created [NativeDisplayBrightness](https://github.com/Bensge/NativeDisplayBrightness), a macOS application for controlling external displays with F1 and F2. It builds on [kfix’s ddcctl](https://github.com/kfix/ddcctl) and [Jon Taylor’s DDC-CI-Tools](https://github.com/jontaylor/DDC-CI-Tools-for-OS-X). The project is distributed under the GNU GPL.

## Tahoe 26 · The brightness indicator stays fixed

**The monitor gets brighter or dimmer, but the on-screen indicator stays at the same level.** This is the behavior kaoskinkae reported in [issue #28](https://github.com/Bensge/NativeDisplayBrightness/issues/28) on September 19, 2025. [ph5cold-sys reported the same symptom](https://github.com/Bensge/NativeDisplayBrightness/issues/28#issuecomment-7332827249) on December 2, 2026. As of December 13, 2026, the discussion contains no confirmed fix.

The application handles two separate tasks. It sends brightness changes to the monitor over DDC/CI and uses Apple’s private BezelServices framework to display the on-screen indicator. The report shows that the two can fall out of sync. The exact cause has not been confirmed.

| What you observe | What to check |
| --- | --- |
| The screen changes brightness but the indicator stays fixed | This matches issue #28. Check the brightness value in the monitor’s own menu if available. |
| Neither the monitor nor the indicator changes | This is a different symptom. Check whether the display supports DDC/CI and whether it is enabled. Record the cable, adapter or dock in use. |
| Only one display responds | Compare each monitor separately and record which connection works. |

The RX 560 temperature report for [RadeonSensor](https://github.com/kaoskinkae/hackintool-kexts/blob/main/RadeonSensor.md) concerns GPU monitoring. It does not establish brightness control compatibility.

## Original releases

[Latest published version · v0.0.5](https://github.com/Bensge/NativeDisplayBrightness/releases/tag/v0.0.5) predates Tahoe. The original project does not publish a Tahoe-specific release. The version used in issue #28 was not specified.

| Version | Published |
| --- | --- |
| [v0.0.2](https://github.com/Bensge/NativeDisplayBrightness/releases/tag/v0.0.2) | 2016-10-24 |
| [v0.0.3](https://github.com/Bensge/NativeDisplayBrightness/releases/tag/v0.0.3) | 2017-01-14 |
| [v0.0.4](https://github.com/Bensge/NativeDisplayBrightness/releases/tag/v0.0.4) | 2017-02-28 |
| [v0.0.5](https://github.com/Bensge/NativeDisplayBrightness/releases/tag/v0.0.5) | 2017-03-01 |

[Original project](https://github.com/Bensge/NativeDisplayBrightness) · [Author’s releases](https://github.com/Bensge/NativeDisplayBrightness/releases) · [Tahoe discussion](https://github.com/Bensge/NativeDisplayBrightness/issues/28)
