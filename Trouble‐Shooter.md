🛠️ Trouble‑Shooter (Final Clean Version)
Troubleshooting
This page covers the most common issues users may encounter when using the minimal Unattended.xml template, along with the likely causes and how to resolve them.

Windows Still Shows OOBE
If you see region, keyboard, network, or Microsoft Account screens, the XML was not applied.
Check:
• 	File name: autounattend.xml
• 	File is in the USB root
• 	USB is FAT32
• 	XML is not inside a folder
• 	XML has no hidden .txt extension
• 	XML is valid and uncorrupted
If any of these are wrong, Windows Setup will ignore the file.

Windows Asks for a Microsoft Account
This means OOBE ran — which should never happen with this template.
Likely causes:
• 	XML not detected
• 	XML syntax error
• 	Incorrect filename
• 	Modified ISO with altered setup behavior
• 	OEM automation, scripts, or provisioning packages interfering
Fix:
• 	Use a clean Microsoft ISO
• 	Re‑download the XML
• 	Verify filename and placement

Setup Ignores the File Entirely
If Windows installs normally without skipping OOBE, Setup never saw the XML.
Common reasons:
• 	Wrong filename
• 	Wrong directory
• 	USB formatted NTFS
• 	XML contains invalid characters
• 	Multi‑partition USB (Setup reads the wrong partition)
• 	Custom ISO with modified Setup behavior
Fix:
• 	Recreate USB using FAT32
• 	Place XML in the root
• 	Validate XML formatting

The First User Has SID 1001 or Higher
This means an account was created before Windows Setup finished.
Causes:
• 	OEM automation created a user
• 	Provisioning package created a user
• 	Script or tool ran during setup
• 	Modified ISO
• 	Manual user creation before first boot
Fix:
• 	Use a clean Microsoft ISO
• 	Ensure no OEM tools or scripts are present
• 	Let Windows complete setup without interruption

Windows Setup Fails to Start or Errors Out
This is almost never caused by the XML.
Likely causes:
• 	Corrupted ISO
• 	Bad USB drive
• 	Faulty USB port
• 	Damaged storage device
• 	BIOS/UEFI misconfiguration
Fix:
• 	Recreate the USB
• 	Try a different port
• 	Re‑download the ISO
• 	Reset BIOS to defaults

System Boots to OOBE After Installation
If OOBE appears after installation, the XML was not applied during Setup.
Check:
• 	Was the XML placed on the USB before booting the installer?
• 	Was it accidentally renamed?
• 	Did you use a second USB drive?
• 	Did Ventoy or Rufus hide the XML?
Fix:
• 	Use a single FAT32 USB
• 	Place autounattend.xml in the root
• 	Boot directly from that USB

Summary
Most issues come down to:
• 	Wrong filename
• 	Wrong location
• 	Wrong USB format
• 	Modified ISO
• 	External automation interfering
When used correctly, this template produces:
• 	No OOBE
• 	No Microsoft Account requirement
• 	A clean SID 1000 local admin
• 	A retail‑aligned, identity‑neutral installation