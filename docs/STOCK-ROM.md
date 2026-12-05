📦 Stock ROM & Firmware Guide

<p align="center">
  <img src="https://img.shields.io/badge/REDMI-K20%20PRO-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/GUIDE-STOCK%20FIRMWARE-00C9A7?style=for-the-badge" />
</p>«A practical guide to understanding stock ROMs, firmware packages, recovery ROMs, Fastboot ROMs, and returning to official software.»

---

📌 Table of Contents

- "What Is a Stock ROM?" (#-what-is-a-stock-rom)
- "Recovery ROM vs Fastboot ROM" (#-recovery-rom-vs-fastboot-rom)
- "Device Codename Warning" (#-device-codename-warning)
- "Before Downloading Firmware" (#-before-downloading-firmware)
- "Understanding Mi Flash Tool" (#-understanding-mi-flash-tool)
- "Returning to Stock ROM" (#-returning-to-stock-rom)
- "Important Safety Notes" (#-important-safety-notes)
- "Resources" (#-resources)

---

🔍 What Is a Stock ROM?

A Stock ROM is the official operating system software released by Xiaomi for its devices.

For the Redmi K20 Pro, official stock software belongs to the MIUI family.

Stock software may be useful when you want to:

- Return from a custom ROM to official software.
- Troubleshoot software-related issues.
- Restore the original system experience.
- Use official Xiaomi software updates.

⚖️ Recovery ROM vs Fastboot ROM

Feature| Recovery ROM| Fastboot ROM
Package format| Usually ".zip"| Usually ".tgz"
Typical method| System updater / recovery| Fastboot with Mi Flash
Computer required| Depends on method| Yes
Use case| Supported system updates| Full software restoration
Compatibility| Exact device and region| Exact device and region

Important: These packages are not interchangeable. Always follow the instructions provided for the exact package and device variant.

⚠️ Device Codename Warning

Do not confuse these device identifiers:

Device| Common identifier
Redmi K20 Pro (custom ROM community)| "raphael"
Redmi K20 Pro (Indian firmware references)| "raphaelin"
Redmi K20 / Mi 9T| "davinci"

Never assume that firmware for one identifier is compatible with another.

Before flashing anything, verify the exact model, region, package name, and maintainer instructions. A wrong firmware package can cause serious problems.

📥 Before Downloading Firmware

Follow this checklist:

- [ ] Verify the exact device model.
- [ ] Verify the firmware region.
- [ ] Check the package filename and version.
- [ ] Download from a trusted source.
- [ ] Verify the checksum if one is provided.
- [ ] Read the installation instructions.
- [ ] Back up photos, documents, and important data.
- [ ] Keep a reliable restoration plan ready.

Never flash a package just because its name contains "K20 Pro".

🖥️ Understanding Mi Flash Tool

Xiaomi Mi Flash Tool is a Windows utility used to flash compatible Xiaomi Fastboot ROM packages.

It is commonly used for official software restoration.

Before using it:

1. Confirm that the Fastboot ROM is intended for your exact device and region.
2. Read the package-specific instructions.
3. Install the required drivers and Mi Flash Tool version.
4. Understand the available flashing options before proceeding.

Flashing Options

Option| Meaning
Clean all| Erases user data
Save user data| Attempts to preserve user data
Clean all and lock| Flashes and relocks the bootloader

Critical warning: Do not select "Clean all and lock" unless you have independently verified that the firmware is official, correct for your exact variant and region, and safe to relock. Relocking with incompatible software can brick a device.

🔄 Returning to Stock ROM

The general restoration process depends on the device's current state and the firmware package.

A safe high-level workflow:

1. Identify your exact device variant.
2. Find the matching official Fastboot ROM.
3. Verify the package and its integrity.
4. Read the instructions for that exact release.
5. Prepare a Windows PC and the required tools if using Fastboot flashing.
6. Follow the package-specific flashing procedure.
7. Verify that the device boots and functions correctly.

There is no single universal flashing command or procedure for every release. Partition layouts, firmware requirements, and anti-rollback restrictions can differ.

🛡️ Important Safety Notes

- Keep a complete backup before modifying partitions.
- Never flash firmware from an unverified source.
- Do not mix packages from different regions.
- Do not use Redmi K20 / "davinci" firmware on a K20 Pro.
- Do not relock the bootloader casually.
- Do not interrupt an active flashing process.
- Follow the instructions of the firmware maintainer.
- If you are unsure about compatibility, stop and verify first.

🌐 Resources

Resource| Link
Xiaomi Mi Unlock| "Official Website" (https://en.miui.com/unlock/download_en.html)
Xiaomi Community| "ROM Resources" (https://new.c.mi.com/global/post/101089)
Redmi K20 Pro Firmware Reference| "DroidForge" (https://droidforge.net/xiaomi/redmi-k20-pro-raphaelin?lang=en)
Firmware Archive| "MiFW" (https://mifw.net/devices/raphaelin)
Custom ROM Device Index| "UnROM" (https://unrom.com/devices/xiaomi/raphael)

---

💜 Final Words

Returning to stock software is not just about downloading a ROM and flashing it. Device compatibility, region, firmware version, and bootloader state all matter.

Research first. Verify everything. Flash responsibly.

---

<p align="center">
  <b>Part of the Redmi K20 Pro ROM Hub</b><br/>
  Built for Android enthusiasts, learners, and custom ROM explorers.
</p>
