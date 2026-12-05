💻 ADB & Fastboot Guide

<p align="center">
  <img src="https://img.shields.io/badge/DEVICE-REDMI%20K20%20PRO-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/TOOLS-ADB%20%26%20FASTBOOT-00C9A7?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ANDROID-DEVELOPMENT-5865F2?style=for-the-badge" />
</p>«A beginner-friendly reference for Android Debug Bridge (ADB), Fastboot, useful commands, and troubleshooting.»

---

📚 Table of Contents

- "What Are ADB and Fastboot?" (#-what-are-adb-and-fastboot)
- "Install Platform Tools" (#-install-platform-tools)
- "Enable USB Debugging" (#-enable-usb-debugging)
- "Useful ADB Commands" (#-useful-adb-commands)
- "Fastboot Mode" (#-fastboot-mode)
- "Useful Fastboot Commands" (#-useful-fastboot-commands)
- "ADB Sideload" (#-adb-sideload)
- "Wireless ADB" (#-wireless-adb)
- "Android Development on Termux" (#-android-development-on-termux)
- "Troubleshooting" (#-troubleshooting)
- "Safety Notes" (#-safety-notes)

---

🧠 What Are ADB and Fastboot?

ADB – Android Debug Bridge

ADB is a command-line tool that allows a computer to communicate with an Android device.

It can be used for:

- Installing and debugging applications.
- Accessing the Android shell.
- Collecting logs.
- Transferring files.
- Rebooting into supported device modes.
- Debugging Android applications.

Fastboot

Fastboot is a protocol used to communicate with a device's bootloader.

Depending on device support, it can be used for:

- Checking bootloader information.
- Querying device variables.
- Flashing supported images.
- Unlocking or locking the bootloader through supported procedures.

ADB and Fastboot work in different device states and are not interchangeable.

📥 Install Platform Tools

Download the official Android SDK Platform Tools:

Official Download:
https://developer.android.com/tools/releases/platform-tools

The package includes:

- "adb"
- "fastboot"

Extract the downloaded archive and open a terminal inside the extracted platform-tools directory.

Check installation:

adb version
fastboot --version

⚙️ Enable USB Debugging

On your Android device:

1. Open Settings.
2. Go to About Phone.
3. Find Build Number.
4. Tap it repeatedly until Developer Options are enabled.
5. Open Developer Options.
6. Enable USB Debugging.
7. Connect the device to your computer.
8. Approve the debugging authorization prompt.

Menu names may differ depending on the ROM.

📱 Useful ADB Commands

Check Connected Devices

adb devices

Open Android Shell

adb shell

Reboot Device

adb reboot

Reboot to Recovery

adb reboot recovery

Reboot to Bootloader

adb reboot bootloader

Install an APK

adb install app.apk

Uninstall an Application

adb uninstall com.example.app

Replace the example package name with the actual application package.

Transfer a File to the Device

adb push file.zip /sdcard/Download/

Copy a File from the Device

adb pull /sdcard/Download/file.zip

Collect Android Logs

adb logcat

Save logs to a text file:

adb logcat -d > logcat.txt

⚡ Fastboot Mode

Fastboot mode allows communication with the bootloader.

Enter Fastboot

From Android:

adb reboot bootloader

Or use the supported hardware-button combination while the phone is powered off.

Check Fastboot Connection

fastboot devices

If the device is detected, its serial number should appear.

Check Device Information

fastboot getvar product

Other variables may be available depending on the bootloader implementation.

Reboot the Device

fastboot reboot

Warning: Fastboot commands can modify important device partitions. Do not execute flashing, erasing, or locking commands without verifying the exact device, image, partition, and maintainer instructions.

📦 ADB Sideload

ADB sideload transfers a compatible package to a recovery environment.

General command:

adb sideload package.zip

Before using it:

1. Boot into a compatible recovery.
2. Enable its ADB Sideload option.
3. Connect the device.
4. Confirm that the recovery is ready.
5. Use only a package intended for that recovery and device.

📡 Wireless ADB

Recent Android versions support wireless debugging.

General setup:

1. Enable Developer Options.
2. Open Wireless Debugging.
3. Connect the phone and computer to the same network.
4. Use the pairing information displayed by Android.

Pair with the displayed address and pairing code:

adb pair IP_ADDRESS:PAIRING_PORT

Connect using the connection address shown on the device:

adb connect IP_ADDRESS:CONNECTION_PORT

Check the connection:

adb devices

The pairing and connection ports may be different. Use the values displayed by your device.

📲 Android Development on Termux

Termux provides a terminal environment on Android.

It can be useful for:

- Running shell scripts.
- Managing Git repositories.
- Working with source code.
- Using supported command-line development tools.
- Running ADB tools where the environment and device permissions allow it.

Example package setup:

pkg update && pkg upgrade
pkg install git
pkg install curl
pkg install wget
pkg install nano

ADB package availability depends on the Termux repository and environment. Check the available package before assuming every desktop command will work.

Note: Android's USB host permissions, kernel support, and device restrictions can affect direct Fastboot access from another Android phone.

🧰 Troubleshooting

Problem| Possible Cause
"adb devices" is empty| USB debugging or driver issue
Device shows unauthorized| Debugging authorization not approved
"fastboot devices" is empty| Driver, cable, or bootloader connection issue
"adb: command not found"| Platform Tools not installed or PATH issue
Sideload fails| Recovery or package compatibility issue
Device disconnects| Cable, USB port, or connection instability
Wireless ADB fails| Pairing or network configuration issue

Quick Troubleshooting Checklist

- Try another reliable USB cable.
- Use another USB port.
- Check USB debugging authorization.
- Reinstall the appropriate drivers on Windows.
- Confirm that the device is in the correct mode.
- Check the installed Platform Tools version.
- Read the complete error message before retrying.

🛡️ Safety Notes

- Never run commands you do not understand.
- Verify the device codename before flashing.
- Keep backups of important data.
- Do not flash images from another device.
- Avoid erasing or formatting unknown partitions.
- Do not relock the bootloader without verifying firmware compatibility.
- Use official Android Platform Tools whenever possible.

---

🌐 Official Resources

Resource| Link
Android Platform Tools| https://developer.android.com/tools/releases/platform-tools
ADB Documentation| https://developer.android.com/tools/adb
Fastboot Documentation| https://developer.android.com/tools/fastboot
Android Developer Guides| https://developer.android.com/
Termux| https://termux.dev/
Redmi K20 Pro ROM Index| https://unrom.com/devices/xiaomi/raphael

---

💜 Final Words

ADB and Fastboot are essential tools for Android development, debugging, recovery, and custom ROM experimentation.

Learn the commands, understand their effects, and verify every operation before executing it.

Learn. Debug. Develop. Flash responsibly.

<p align="center">
  <b>Redmi K20 Pro ROM Hub</b><br/>
  Built for Android enthusiasts, developers, and learners.
</p>
