### A Technical Case Study - Firmware Verification, ADB Diagnostics & Android Setup Troubleshooting

**Author:** Zainab Ekramy  
**Field:** Cybersecurity | Android Security | Technical Troubleshooting
**Linkedin:** [Linkedin.com/in/zainab-ekramy](https://www.linkedin.com/in/zainab-ekramy

)
---

## 1. Introduction

This case study documents the recovery of a REDMAGIC 5G smartphone (NX659J-EEA) following a motherboard replacement and subsequent software-related issues.

The device had been serviced by a technician who replaced its motherboard. After the repair, the phone experienced several problems, including an unlocked bootloader lead to banking application security warnings that the device is unauthorized, and a setup verification screen requesting credentials that were unavailable.

The objective was to investigate the device's state, identify the source of the problems, restore compatible firmware, and successfully complete the Android setup process.

## 2. Initial Situation

The device presented several issues:

- The bootloader was unlocked.
- Banking applications detected the device as potentially unauthorized.
- The installed firmware configuration did not match the expected device configuration.
- After installing firmware and attempting to restore the bootloader state, the device requested the previous screen-lock PIN.
- The original PIN was unavailable.

<img width="300" alt="Screenshot 2026-12-26 205928" src="https://github.com/user-attachments/assets/ca6499ac-b90e-4fb9-a471-75497e7e875c" />


The motherboard's previous ownership and configuration were unknown, so the possibility of previously configured credentials was considered.

# 3. Understanding Android Bootloader Security

The bootloader is a low-level component responsible for initializing the device and loading the Android operating system.

Android uses verified boot mechanisms to help ensure that the software being loaded has not been modified in an unauthorized manner.

An unlocked bootloader can allow modifications to system partitions and firmware. This may affect the device's security posture and cause some applications to reject the device.

In this investigation, restoring the bootloader state was one of the initial objectives.

However, changing the bootloader state did not resolve the credential verification issue, so further investigation was necessary.

## 4. Understanding Android Debug Bridge (ADB)

Android Debug Bridge (ADB) is a command-line tool that allows a computer to communicate with an Android device for debugging, diagnostics, and development purposes.

ADB follows a client-server architecture consisting of three main components:

1. **ADB Client:** Runs on the computer and sends commands initiated by the user.
2. **ADB Server:** Runs on the computer and manages communication with connected Android devices.
3. **adbd (ADB Daemon):** Runs on the Android device and receives and processes authorized ADB requests.

When USB debugging is enabled and the connected computer is authorized by the device, ADB can establish a debugging connection over USB.

This connection allows developers and technical investigators to inspect system information, retrieve diagnostic data, and interact with supported Android shell interfaces.

#### Verifying the ADB Connection

I used:
```bash
adb devices
```

The device appeared with the status:
<img width="782" height="107" alt="Pasted image 20261226211754" src="https://github.com/user-attachments/assets/cfed4267-0cc3-4a86-8ff6-bbb00c8a0376" />

This confirmed that the computer could communicate with the phone through an authorized ADB connection.

In this investigation, ADB was used to identify the active Android activity, inspect device properties, and examine the Android setup state.

# 5. Investigating the Active Android Activity

One of the most important steps was identifying which Android component was displaying the credential verification screen.

I used the following command:
```bash
adb shell dumpsys activity activities | grep -E 'mResumedActivity|topResumedActivity'
```

The initial output included:
```text
com.android.settings/.password.ConfirmLockPassword
```

This indicated that the active screen belonged to Android Settings and was associated with lock-screen credential verification.

Later, after the Android 11 update, the active activity changed to:
```text
com.google.android.gms/.auth.uiflows.minutemaid.MinuteMaidActivity
```

This indicated that Google Play Services was displaying an account authentication flow.

This distinction was important because Android screen-lock verification and Google Factory Reset Protection (FRP) are separate security mechanisms.


# 6. Understanding the Android Setup State

During the investigation, I examined Android's setup-state information.

Android maintains settings that indicate whether the initial device setup process has been completed.

One of these settings is:
`user_setup_complete`

To inspect its current value, I used:
```bash
adb shell settings get secure user_setup_complete
```

<img width="1228" height="167" alt="Pasted image 20261226213251" src="https://github.com/user-attachments/assets/1ca6712c-62cc-46fb-b441-0e25482a4f85" />

This is a read-only diagnostic command that retrieves the value from Android's Secure Settings database.

It is useful when investigating the device's setup state.

**Important distinction:** This setting is an indicator of setup completion. Its value alone does not establish whether FRP is enabled, disabled, or successfully resolved.

---

# 7. Firmware Investigation and Verification

After investigating the initial credential issue, I decided to examine a newer official firmware release.

The selected firmware was:
**REDMAGIC 5G V770 - Android 11**

Official firmware source:
[https://rom.download.nubia.com/Europe/NX659_V1S/V770/NX659J-update.zip](https://rom.download.nubia.com/Europe/NX659_V1S/V770/NX659J-update.zip)

Before installation, I verified the firmware metadata to ensure that the target device matched the installed device variant.

### Firmware Metadata

| Property          | Value                 |
| ----------------- | --------------------- |
| Target Device     | NX659J-EEA            |
| Android Version   | 11                    |
| SDK Version       | 30                    |
| Build             | NX659J_EUCommon_V7.70 |
| Incremental Build | nubia.20221012.132839 |
| Security Patch    | 2022-08-01            |
| OTA Type          | BLOCK                 |

### Checking Archive Integrity

I tested the downloaded firmware archive using:
```bash
unzip -t ~/Downloads/NX659J-V770-fresh.zip
```

The archive passed the integrity test:
```text
No errors detected in compressed data.
```

### SHA-256 Verification
I calculated the SHA-256 hash:
```bash
sha256sum ~/Downloads/NX659J-V770-fresh.zip
```

The resulting hash was:
```text
de5def2887e61cb2ecf841f7f39f2431bb167b03f5cfd3f2374cc6882d9a8d17
```

I also compared the hash of the original firmware file with the copy stored on the USB drive.
Both hashes matched, confirming that the copied archive had the same contents as the original.

---
# 8. Firmware Installation

After completing the verification process, I prepared the firmware for installation.

The installation process involved:

1. Copying the firmware archive to a USB drive.
2. Connecting the USB drive to the phone through a USB OTG adapter.
3. Entering the stock recovery environment.
4. Selecting the update package from the USB storage.
5. Completing the firmware installation.

The update was successfully installed, and the device booted into Android 11.

However, the setup process still required further attention.

A Google Account verification option appeared during the initial setup flow.

<img width="400" alt="Pasted image 20261226212036" src="https://github.com/user-attachments/assets/0970492d-e69b-49d5-af47-d9c43bc7ec12" />

---

# 9. Open-Source Research and ADB Investigation

During the investigation, I searched for open-source projects related to Android setup and FRP troubleshooting.

I discovered and reviewed:

**ADB-FRP-Bypass - quitehacker**

GitHub Repository:
[https://github.com/quitehacker/ADB-FRP-Bypass](https://github.com/quitehacker/ADB-FRP-Bypass)

I cloned the repository to my Kali Linux environment and reviewed its README.

The repository describes ADB-based approaches involving Android setup-state settings.

This provided a starting point for investigating how Android handles setup completion and how changes in setup-state information may affect the initial setup flow.

I then examined the device's response to the ADB-related setup-state changes.

Following the experiment, a new **Skip** option appeared during the Google account verification stage.

The device subsequently completed the setup process and reached the Android Home Screen.

This was the key observed result of the investigation.

---

# 10. Final Result and Device Verification

The device successfully completed its initial setup and became accessible again.

I was able to reach:

- The Android Home Screen.
- System Settings.
- Installed applications.
- Normal device navigation.

### Final Device Specifications

|Property|Result|
|---|---|
|Manufacturer|nubia|
|Model|NX659J|
|Device Variant|NX659J-EEA|
|Product|REDMAGIC 5G|
|Android Version|11|
|SDK Version|30|
|Firmware Build|NX659J_EUCommon_V7.70|
|Security Patch|2022-08-01|
|Hardware Platform|Qualcomm Kona|
|CPU Architecture|ARM64|
|Total RAM|Approximately 8 GB|
|Data Partition Size|Approximately 110 GB|

### Bootloader and Verified Boot State

**Bootloader Locking Command**
After checking the bootloader status, I used the following Fastboot command to request bootloader relocking:
```
fastboot flashing lock
```

The device then displayed a confirmation screen explaining the consequences of locking the bootloader. I selected **LOCK THE BOOTLOADER** to proceed.

<img width="300" alt="Pasted image 20261226194725" src="https://github.com/user-attachments/assets/e1923b0d-24ad-468e-815b-1d924d2e6462" />


The final diagnostic information included:
```text
ro.boot.verifiedbootstate = green
ro.boot.flash.locked = 1
ro.boot.vbmeta.device_state = locked
```

These values indicated that the bootloader was locked and Android reported a green verified-boot state.

---

# 11. Technical Skills Demonstrated

This project provided practical experience in several areas:

|Technical Area|Practical Experience|
|---|---|
|Linux|Command-line operations and file management|
|ADB|Android device communication and diagnostics|
|Android Internals|Activity identification and setup-state inspection|
|Firmware Analysis|OTA metadata and device compatibility verification|
|File Integrity|ZIP testing and SHA-256 verification|
|Android Recovery|Firmware installation through stock recovery|
|Open-Source Research|Reviewing and evaluating a GitHub project|
|Troubleshooting|Investigating and resolving a multi-stage device issue|

---

# 12. Challenges and Lessons Learned

### 1. Similar Screens Can Represent Different Security Mechanisms

A screen requesting credentials does not necessarily indicate the same underlying security mechanism.
Identifying the active Android activity helped distinguish between lock-screen credential verification and Google's account authentication flow.

### 2. Firmware Compatibility Must Be Verified

A firmware package should not be selected based on its version number alone.
Device identifiers, OTA metadata, archive integrity, and file hashes are important verification steps.

### 3. ADB Is More Than a Command-Line Utility

ADB can provide valuable insight into Android's internal state, making it useful for debugging and technical investigations.

### 4. Preserve Evidence During Troubleshooting

One lesson I learned was the importance of recording terminal outputs and saving screenshots throughout an investigation.
Although the device was successfully recovered, some intermediate outputs were not preserved.

---

# 13. Conclusion

What initially appeared to be a phone repair developed into a practical investigation involving Android internals, firmware verification, ADB diagnostics, and Android setup troubleshooting.
The most valuable part of this experience was not simply getting the device working again.
It was learning how to investigate an unfamiliar technical problem, distinguish between different Android security mechanisms, verify firmware before installation, and use diagnostic tools to understand the device's behavior.
**The key lesson: Investigate first, verify your assumptions, and document every important step.**

---
### Disclaimer

This case study describes an experiment performed on a personally owned REDMAGIC 5G device.
It is a device recovery and troubleshooting case study, not a claim of discovering a new Android vulnerability or developing an independent FRP bypass tool.
The observed results apply to the tested device and configuration and should not be assumed to work on other devices or Android versions.

**Author: Zainab Ekramy**  
Cybersecurity Student | Aspiring Penetration Tester
