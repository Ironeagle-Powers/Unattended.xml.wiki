# FAQ

This page answers the most common questions about the minimal Unattended.xml template and how it behaves during Windows Setup.

---

## General Questions

### Does this file create any accounts?
No. The XML does not create users.  
Windows creates the first local administrator naturally during setup, which results in a clean SID ending in **1000**.

### Does this bypass Microsoft Account requirements?
No. Nothing is bypassed.  
The Microsoft Account requirement only appears during OOBE, and this template simply skips OOBE entirely.

### Is this safe to use online?
Yes.  
Because OOBE never runs, the Microsoft Account requirement never appears, even when connected to the internet.  
Windows Update, drivers, and metadata still work normally.

### Does this modify Windows?
No.  
It uses only documented Windows Setup components.  
No registry edits, no scripts, no hacks, no provisioning packages.

### Does this debloat Windows?
No.  
This project is not a debloat tool and does not remove or alter system components.

### Does this activate Windows?
No.  
The public version contains no product keys and performs no activation.

---

## Purpose and Use Cases

### Who is this for?
- Users who want a clean, identity‑neutral Windows installation  
- People inheriting or repurposing devices  
- Anyone who wants a retail‑aligned baseline without cloud identity  
- Users who want a predictable SID 1000 local admin  

### Who is this NOT for?
- Enterprise deployments  
- Autopilot / Azure AD join scenarios  
- Debloat scripts or modding tools  
- Automated provisioning systems  
- Anyone who needs custom user creation or domain join  

---

## Behavior and Technical Details

### Why does this work online?
Because OOBE is the only stage that enforces Microsoft Account sign‑in.  
Skipping OOBE removes the requirement entirely.

### Why is minimalism important?
Adding components like:
- User creation  
- Scripts  
- Registry edits  
- Debloat routines  
- Provisioning packages  

…can trigger identity pipelines or break online behavior.

### Why is the SID 1000 important?
SID 1000 is the default first local administrator.  
It indicates a clean, identity‑neutral baseline with no inherited accounts.

---

## Troubleshooting

### Windows still shows OOBE
This means the XML was not applied.  
Check:
- File name (autounattend.xml for USB root)  
- USB formatting (FAT32 recommended)  
- XML syntax  

### Windows asks for a Microsoft Account
This means OOBE ran.  
Verify:
- The XML is in the correct location  
- The file is not corrupted  
- No other automation tools are interfering  

### Setup ignores the file
Common causes:
- Wrong filename  
- Wrong directory  
- Modified ISO with altered setup behavior  
- XML formatting errors  

### The install created a user with SID 1001 or higher
This means an account was created before Windows Setup finished.  
Ensure:
- No scripts or provisioning packages are present  
- No OEM automation is running  