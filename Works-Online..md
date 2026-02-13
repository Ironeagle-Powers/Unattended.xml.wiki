# Works Online

Most guides recommend staying offline during Windows installation to avoid being forced into a Microsoft Account.  
This project takes a different approach.

The key insight is simple:  
**Windows only enforces Microsoft Account requirements during OOBE.**  
If OOBE never runs, the requirement never appears — even when connected to the internet.

---

## Why This Method Is Safe Online

This Unattended.xml file does not:
- Create accounts
- Join Azure AD
- Join a domain
- Add provisioning packages
- Run scripts
- Modify registry keys
- Trigger identity-related components

Because of this, Windows Setup behaves exactly like a normal installation—just without OOBE.

### While online, Windows still:
- Downloads updates
- Retrieves driver metadata
- Applies cumulative patches
- Installs hardware support
- Syncs time and region data

All of this happens *before* identity is ever needed.

---

## What Does *Not* Happen Online

Because OOBE is skipped, the following never occur:
- Microsoft Account enforcement
- “Let’s add your Microsoft Account” screens
- Forced online sign-in
- Cloud binding
- Device registration
- Insider re-enrollment
- OEM identity carryover

The system remains identity-neutral.

---

## The Architectural Reason This Works

Windows Setup has two major phases:

1. **Setup (offline phase)**  
   - Disk partitioning  
   - Image deployment  
   - Driver injection  
   - Update integration  

2. **OOBE (identity phase)**  
   - Microsoft Account requirement  
   - Cloud identity binding  
   - Device registration  
   - Consumer experience  

This project removes Phase 2 entirely.

When OOBE is skipped:
- No identity pipeline runs  
- No cloud requirement is triggered  
- No account is created  
- Windows falls back to its natural behavior  

This fallback behavior is documented and intentional.

---

## Benefits of Staying Online

### 1. Faster Setup
Updates and drivers install during setup instead of after first boot.

### 2. Cleaner Baseline
No cloud identity is ever attached to the machine.

### 3. No Offline Workarounds
No need to unplug Ethernet or disable Wi-Fi.

### 4. Fully Compliant
This method uses only documented Windows Setup behavior.

### 5. Predictable Results
The first local admin is always created naturally with SID **1000**.

---

## Summary

This template works online because:
- OOBE is the only stage that requires a Microsoft Account  
- OOBE never runs  
- Windows falls back to its natural, identity-neutral behavior  
- All online features (updates, drivers) still function normally  

Nothing is bypassed.  
Nothing is hacked.  
Nothing is modified.  

Windows simply follows its own documented logic.

TL;DR:

The unattended file works with or without internet because it doesn’t rely on unsupported tricks. It doesn’t bypass Microsoft account requirements — it simply uses valid, documented methods that Windows already supports.
