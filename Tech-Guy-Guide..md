# Tech Pro Guide: Clearing Device “Past” and Microsoft Dead Accounts with Minimal Unattend.xml

## **Overview**
As a technician, refurbisher, or support pro, you regularly need to return Windows systems to a “never-owned, never-joined, never-contaminated” state—removing all traces of prior ownership, cloud or organizational account ties, and user identity artifacts. This guide explains how to use the [Ironeagle-Powers/Unattended.xml](https://github.com/Ironeagle-Powers/Unattended.xml) minimalist XML template to achieve a truly clean Windows 11 installation.

---

## **Why Use This Method?**
- **Bypasses OOBE:** Ensures no Microsoft or Azure AD account prompt—setup never asks for old or org credentials.
- **Eliminates Identity “Ghosts”:** No inherited organization, user, or Microsoft Account tie-in after install.
- **Online-Safe:** You can stay connected during install—no need to unplug ethernet or Wi-Fi.
- **No Hacks/Scripts:** Uses only documented Windows Setup features; 100% supportable.

---

## **Preparation Steps**
1. **Backup any data from the device you wish to retain.**  
   *This method wipes all user and local content.*

2. **Download or build a clean Windows 11 installation media** (USB/DVD/ISO).
    - [Download directly from Microsoft](https://www.microsoft.com/software-download/windows11)

3. **Download the Unattended.xml template** from this repository.
    - Get it from [Unattended.xml](https://github.com/Ironeagle-Powers/Unattended.xml/blob/main/Unattended.xml)
    - Edit the `<LocalAccount><Name>YOUR_ADMIN_NAME</Name>` field to set the default local administrator’s username, if needed.

4. **Copy the Unattended.xml file to your installer’s `sources` directory.**  
    - Example: If your USB is drive `E:`, then place it at `E:\sources\Unattended.xml`

---

## **Installation Steps (Wiping Board & Account Past)**
1. **Insert USB/DVD, boot the target device to Windows Setup.**
    - Ensure the device is online (connected via Ethernet or Wi-Fi) for updates/drivers.

2. **Proceed with a full custom install.**  
    - *In the “Where do you want to install Windows?” step, delete all partitions, then create new.*
    - This erases any file/system traces of previous users.

3. **Let Windows Setup run unattended.**
    - The Unattended.xml will:
        - Randomize the PC name and locale (if configured)
        - Skip OOBE entirely—no prompts for Microsoft or work/school account
        - Create only the local admin you specified

4. **Post-Install:**  
   - Windows will be fully updated, driver-complete, and globally “disentangled” from previous ownership or cloud provisioning.
   - No residual Azure, MSA, organizational, or previous "First Boot" data.

---

## **Verification & Finalization Checklist**
- ✅ Boot as the local admin you specified (no cloud sign-in)
- ✅ Check “Access work or school” in Settings—should be blank
- ✅ No “Enrolled to organization” notifications
- ✅ “System Information” should show only local/workgroup context
- ✅ You can optionally rename/re-provision as needed or create new accounts for the new user

---

## **FAQ (for Pros)**
- **Q: Does this remove BitLocker or Intune policies?**  
  *A: Yes, provided you delete all drive partitions during setup. Firmware-level restrictions (like BIOS/UEFI passwords or Autopilot enrollment) require OEM/service intervention.*

- **Q: Does ‘board identity’ (e.g., asset tag, serial) persist?**  
  *A: Serial/asset is hardware-level and persists, but Windows will not draw old organization/user config from it after clean install. For asset tag removal, see device-specific service manuals.*

- **Q: What if Microsoft/Org prompts still appear?**  
  *A: Double-check that Unattended.xml is in the correct `/sources` directory and that you performed a full, not “reset,” install. Some locked enterprise devices may require additional steps.*

---

## **Further Resources**
- Official [Microsoft Unattend.xml Reference](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/appendix-a-available-windows-setup-answer-file-settings)
- Project Wiki: [Unattended.xml Wiki](https://github.com/Ironeagle-Powers/Unattended.xml/wiki)
- Troubleshooting: See the [Trouble‐Shooter](https://github.com/Ironeagle-Powers/Unattended.xml/wiki/Trouble‐Shooter) wiki page

---

*With this method, you set up hardware as if it rolled off the factory line—no matter where it came from!*
