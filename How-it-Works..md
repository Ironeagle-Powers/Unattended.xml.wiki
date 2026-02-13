# How It Works

This project uses a minimal Unattended.xml file that instructs Windows Setup to skip OOBE (Out‑of‑Box Experience) without creating accounts, modifying identity, or altering system behavior.

The result is a clean, retail‑aligned installation that behaves exactly like a normal Windows setup—just without the OOBE stage.

---

## Core Behavior

### 1. OOBE Is Skipped
The XML tells Windows Setup to bypass the Out‑of‑Box Experience.  
This prevents:
- Microsoft Account prompts  
- Cloud identity binding  
- Device registration  
- Consumer experience settings  

Because OOBE never runs, none of these identity pipelines activate.

---

### 2. Windows Creates the First Local Administrator Naturally
Since the XML does **not** create a user, Windows falls back to its default behavior:
- It generates the first local admin account  
- That account receives the SID ending in **1000**  
- No cloud identity is attached  
- No previous identity is inherited  

This is the cleanest possible baseline.

---

### 3. No Identity Is Injected
The XML does not:
- Create accounts  
- Join Azure AD  
- Join a domain  
- Add provisioning packages  
- Run scripts  
- Modify registry keys  

This keeps the system identity‑neutral.

---

### 4. Online‑Safe by Design
Because OOBE is skipped:
- The Microsoft Account requirement never appears  
- Windows Update works normally  
- Drivers and metadata download as usual  
- No cloud enrollment occurs  

The system behaves like a normal install—just without the identity stage.

---

## Why Minimalism Matters

Adding extra components (user creation, scripts, debloat routines, registry edits) can:
- Trigger identity pipelines  
- Break online behavior  
- Cause OOBE to run anyway  
- Create non‑SID‑1000 accounts  
- Introduce unintended side effects  

This project intentionally avoids all of that.

---

## Summary

This template works because it aligns with Windows Setup’s documented behavior:
- Skip OOBE  
- Let Windows create the first user  
- Avoid identity injection  
- Stay compliant  
- Stay minimal  

Nothing is hacked, bypassed, or modified.  
Windows simply follows its own fallback logic.