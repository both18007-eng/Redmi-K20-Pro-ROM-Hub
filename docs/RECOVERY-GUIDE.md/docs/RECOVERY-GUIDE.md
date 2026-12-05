🛠️ Custom Recovery Guide

<p align="center">
  <img src="https://img.shields.io/badge/DEVICE-REDMI%20K20%20PRO-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/TOPIC-CUSTOM%20RECOVERY-00C9A7?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ANDROID-TOOLS-5865F2?style=for-the-badge" />
</p>«Learn about custom recoveries, backups, ADB sideload, and recovery troubleshooting for the Redmi K20 Pro.»

---

📚 Table of Contents

- "What Is a Custom Recovery?" (#-what-is-a-custom-recovery)
- "Popular Recovery Projects" (#-popular-recovery-projects)
- "Recovery Compatibility" (#-recovery-compatibility)
- "Entering Recovery Mode" (#-entering-recovery-mode)
- "ADB Sideload" (#-adb-sideload)
- "Backup and Restore" (#-backup-and-restore)
- "Common Recovery Problems" (#-common-recovery-problems)
- "Safety Checklist" (#-safety-checklist)
- "Resources" (#-resources)

---

🧠 What Is a Custom Recovery?

A custom recovery is a separate boot environment that provides tools for maintaining and modifying Android devices.

Depending on the recovery and device support, it may allow you to:

- Install compatible ROM packages.
- Install supported ZIP packages.
- Create and restore backups.
- Use ADB sideload.
- Access recovery logs and troubleshooting tools.
- Format or wipe supported partitions.

A recovery is not a complete Android operating system. It is a maintenance environment.

🌌 Popular Recovery Projects

1. TWRP

Team Win Recovery Project is a well-known custom recovery project.

Common features include:

- Touch-based interface.
- ZIP package installation.
- Backup and restore features on supported devices.
- ADB sideload.
- File management.

Website: https://twrp.me/

2. OrangeFox Recovery

OrangeFox is another custom recovery project used by Android enthusiasts.

Depending on the device build, features may include:

- Touch-based navigation.
- ZIP installation.
- Backup and restore.
- File management.
- ADB support.

Website: https://orangefox.download/

3. Device-Specific Recovery Builds

Some ROM maintainers provide their own recovery images.

These may be recommended for particular Android versions or installation procedures.

Always use the recovery recommended by the ROM maintainer. A recovery that worked with an older ROM may not work with a newer release.

⚠️ Recovery Compatibility

Before downloading a recovery, verify:

Requirement| What to Check
Device| Redmi K20 Pro
Community codename| "raphael"
Variant| Confirm exact device compatibility
Android version| Recovery support for the target ROM
Partition layout| Follow maintainer instructions
Build source| Official maintainer or trusted project

Do not confuse the Redmi K20 Pro with the Redmi K20 / Mi 9T ("davinci").

Never flash a recovery image simply because it mentions the Redmi K20 series.

🔑 Entering Recovery Mode

The method depends on the current ROM and recovery setup.

Hardware Button Method

1. Power off the device.
2. Press and hold the appropriate recovery key combination.
3. Release the buttons when the recovery screen appears.

The usual recovery combination on many Xiaomi devices is Power + Volume Up, but button behavior can vary with device condition and software state.

From an Existing Android System

Some ROMs provide a restart menu with a Recovery option.

If available:

1. Open the power menu.
2. Select Restart.
3. Choose Recovery, if shown.

Do not assume every ROM includes this option.

💻 ADB Sideload

ADB sideload allows a compatible package to be transferred from a computer to a recovery environment.

It is commonly used when normal file access is unavailable.

General Workflow

1. Boot into a compatible recovery.
2. Find and enable the ADB Sideload option.
3. Connect the phone to a computer with USB debugging/ADB support as required by the recovery.
4. Confirm that the recovery is waiting for a sideload connection.
5. Follow the exact package installation instructions.

Example command:

adb sideload package.zip

Replace "package.zip" with the exact filename of your downloaded package.

Important: This is a general ADB example, not a universal flashing procedure. The recovery must support sideload, and the package must be intended for that installation method.

💾 Backup and Restore

Backups are essential before modifying partitions or installing a new ROM.

Depending on recovery support, available backup options may include:

- Boot
- Vendor
- System
- Data
- Other device-specific partitions

Backup Checklist

- [ ] Back up personal files separately.
- [ ] Check which partitions the recovery can actually back up.
- [ ] Save backups outside the phone when possible.
- [ ] Verify that the backup files are accessible.
- [ ] Keep a copy of important data on another device.

Restore Checklist

1. Confirm that the backup belongs to the same device.
2. Check the ROM and partition compatibility.
3. Read the recovery-specific restore instructions.
4. Restore only the required partitions.
5. Reboot only after the operation completes successfully.

A recovery backup is not guaranteed to include every partition or protect against every kind of failure.

🧰 Common Recovery Problems

Problem| Possible Reason
Recovery cannot decrypt data| Encryption or recovery compatibility issue
Internal storage shows 0 MB| Encryption or data-mounting problem
ADB device not detected| Driver, cable, port, or ADB issue
Sideload fails| Unsupported package or transfer issue
ZIP installation error| Wrong package, firmware, or recovery
Backup cannot mount storage| Filesystem or partition issue
Recovery bootloop| Incompatible recovery image or configuration

Troubleshooting Tips

- Check the recovery build and its supported Android versions.
- Read the installation log before retrying.
- Verify the package checksum.
- Use a reliable USB cable and port.
- Avoid formatting partitions without understanding the consequences.
- Ask the recovery or ROM maintainer for device-specific guidance.

🛡️ Safety Checklist

- [ ] Confirm the exact device and codename.
- [ ] Download recovery only from a trusted source.
- [ ] Verify the recovery image and checksum when available.
- [ ] Read the maintainer's installation instructions.
- [ ] Back up important data.
- [ ] Keep a working stock firmware restoration plan.
- [ ] Never flash images intended for another device.
- [ ] Do not interrupt an active flashing operation.
- [ ] Avoid wiping or formatting unknown partitions.

---

🌐 Resources

Resource| Link
TWRP Official Website| https://twrp.me/
OrangeFox Official Website| https://orangefox.download/
Android Platform Tools| https://developer.android.com/tools/releases/platform-tools
ADB Documentation| https://developer.android.com/tools/adb
Redmi K20 Pro ROM Index| https://unrom.com/devices/xiaomi/raphael
Xiaomi Community| https://new.c.mi.com/global/post/101089

---

💜 Final Words

A custom recovery is one of the most useful tools in Android development and customization.

But recovery compatibility matters. Always verify the device, build, Android version, and installation instructions before making changes.

Understand first. Back up everything. Flash responsibly.

<p align="center">
  <b>Redmi K20 Pro ROM Hub</b><br/>
  Built for Android enthusiasts, developers, and learners.
</p>
