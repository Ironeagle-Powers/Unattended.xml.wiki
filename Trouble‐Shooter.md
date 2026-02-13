# Troubleshooting

This page covers the most common issues users may encounter when using the minimal Unattended.xml template, along with the likely causes and how to resolve them.

---

## Windows Still Shows OOBE

If you see the OOBE screens (region, keyboard, network, Microsoft Account), the XML was not applied.

### Check the following:
- The file is named **autounattend.xml** (USB root)  
- The USB is formatted **FAT32**  
- The XML is in the **root directory** of the USB  
- The XML is not inside a folder  
- The XML has no hidden `.txt` extension  
- The XML is valid and not corrupted  

If any of these are wrong, Windows Setup will ignore the file.

---

## Windows Asks for a Microsoft Account

This means OOBE ran, which should never happen with this template.

### Likely causes:
- The XML was not detected  
- The XML has a syntax error  
- The file was renamed incorrectly  
- The ISO has modified setup behavior (common with custom ISOs)  
- Another automation tool (OEM, script, provisioning package) interfered  

### Fix:
- Use a clean, official Microsoft ISO  
- Re‑download the XML  
- Verify the file name and placement  

---

## Setup Ignores the File Entirely

If Windows installs normally without skipping OOBE, Setup never saw the XML.

### Common reasons:
- Wrong filename (must be **autounattend.xml**)  
- Wrong location (must be USB root)  
- USB formatted NTFS instead of FAT32  
- XML contains invalid characters or formatting  
- Using a multi‑partition USB where Setup reads the wrong partition  
- Using a custom ISO with altered Setup behavior  

### Fix:
- Recreate the USB using FAT32  
- Place the XML in the root directory  
- Validate the XML formatting  

---

## The First User Has SID 1001 or Higher

This means an account was created *before* Windows Setup finished.

### Causes:
- OEM automation created a user  
- A provisioning package created a user  
- A script or tool ran during setup  
- You used a modified ISO  
- You manually created a user before first boot  

### Fix:
- Use a clean Microsoft ISO  
- Ensure no OEM tools or scripts are present  
- Let Windows complete setup without interruption  

SID **1000** is the expected, clean baseline.

---

## Windows Setup Fails to Start or Errors Out

This is almost never caused by the XML.

### Likely causes:
- Corrupted ISO  
- Bad USB drive  
- Faulty USB port  
- Damaged storage device  
- BIOS/UEFI misconfiguration  

### Fix:
- Recreate the USB  
- Try a different port  
- Re-download the ISO  
- Reset BIOS to defaults  

---

## The System Boots to OOBE After Installation

If you see OOBE *after* installation, the XML was not applied during Setup.

### Check:
- Did you place the XML on the USB before booting the installer?  
- Did you accidentally rename it?  
- Did you use a second USB drive?  
- Did you use Ventoy or Rufus in a mode that hides the XML?  

### Fix:
- Use a single FAT32 USB  
- Place **autounattend.xml** in the root  
- Boot directly from that USB  

---

## Summary

Most issues come down to:
- Wrong filename  
- Wrong location  
- Wrong USB format  
- Modified ISO  
- External automation interfering  

When used correctly, this template produces:
- No OOBE  
- No Microsoft Account requirement  
- A clean SID 1000 local admin  
- A retail‑aligned, identity‑neutral installation  