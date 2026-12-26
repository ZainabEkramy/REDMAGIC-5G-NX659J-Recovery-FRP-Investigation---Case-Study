# REDMAGIC-5G-NX659J-Recovery-FRP-Investigation / Case-Study

A personal device-recovery investigation covering firmware verification, ADB diagnostics, Android setup-state analysis, and bootloader state restoration.

> **Disclaimer:** This is a personal case study on a device I own. It is not a FRP-bypass tool, not a vulnerability disclosure, and not a claim that these results generalize to other devices or Android versions.

## Background

After a motherboard replacement, the device had an unlocked bootloader, banking apps flagged it as unauthorized, and the initial setup flow requested credentials that were unavailable.

## What I did

- **ADB diagnostics**: confirmed authorized connection with `adb devices`; inspected the active activity with `dumpsys activity activities` to distinguish lock-screen PIN verification (`ConfirmLockPassword`) from Google account authentication (`MinuteMaidActivity`).
- **Setup-state analysis**: read `user_setup_complete` via `adb shell settings get secure user_setup_complete` as a diagnostic indicator.
- **Firmware verification**: validated OTA metadata against the device variant (NX659J-EEA, Android 11, SDK 30, build V7.70), ran `unzip -t` for archive integrity, and verified SHA-256 (`de5def28...d9a8d17`).
- **Firmware installation**: installed the verified package through stock recovery via USB OTG.
- **Bootloader restoration**: relocked with `fastboot flashing lock`; confirmed `ro.boot.verifiedbootstate=green`, `ro.boot.flash.locked=1`, `ro.boot.vbmeta.device_state=locked`.
- **Outcome**: setup completed, device reached the Home Screen and normal operation.

## Skills demonstrated

Linux CLI · ADB · Android internals · activity/setup-state inspection · OTA metadata & hash verification · stock recovery flashing · open-source research · troubleshooting documentation.

## Key lessons

1. Similar credential screens can represent different security mechanisms — identify the active activity first.
2. Verify firmware compatibility by device identifiers, metadata, integrity, and hashes — not version number alone.
3. Preserve terminal outputs and screenshots throughout an investigation.

## References

- [quitehacker/ADB-FRP-Bypass](https://github.com/quitehacker/ADB-FRP-Bypass) - reviewed as a research starting point for setup-state behavior.

---
*Author: Zainab Ekramy - Cybersecurity student | Aspiring penetration tester*
