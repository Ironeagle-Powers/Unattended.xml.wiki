# Why It Works Online

Most guides recommend staying offline during Windows installation to avoid being forced into a Microsoft Account.  
This project takes a different approach.

The key insight is simple:  
**Windows only enforces Microsoft Account requirements during OOBE.**  
If OOBE never runs, the requirement never appears — even when connected to the internet.

---

## The Core Principle

### OOBE is the only stage where cloud identity is required.
When OOBE is skipped:
- No Microsoft Account prompt appears
- No cloud identity pipeline activates
- No device registration occurs
- No consumer experience settings are applied

Windows Setup simply continues without ever entering the identity stage.

---

## Why This Template Is Safe Online

This Unattended.xml file does **not**:
- Create accounts  
- Join Azure AD  
- Join a domain  
- Add provisioning packages  
- Run scripts  
- Modify registry keys  
- Trigger identity‑related components  

Because of this, Windows behaves exactly like a normal installation — just without OOBE.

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
- Forced online sign‑in  
- Cloud binding  
- Insider re‑enrollment  
- OEM identity carryover  
- Device registration with Microsoft  

The system remains identity‑neutral.

---

## Benefits of Staying Online

### 1. Faster Setup
Updates and drivers install during setup instead of after first boot.

### 2. Cleaner Baseline
No cloud identity is ever attached to the machine.

### 3. No Offline Workarounds
No need to unplug Ethernet or disable Wi‑Fi.

### 4. Fully Compliant
This method uses only documented Windows Setup behavior.

### 5. Predictable Results
The first local admin is always created naturally with SID **1000**.

---

## Summary

This template works online because:
- OOBE is the only stage that requires a Microsoft Account  
- OOBE never runs  
- Windows falls back to its natural, identity‑neutral behavior  
- All online features (updates, drivers) still function normally  

Nothing is bypassed.  
Nothing is hacked.  
Nothing is modified.  

Windows simply follows its own documented logic.