TL;DR:
The unattended file works with or without internet because it doesn’t rely on unsupported tricks. It doesn’t bypass Microsoft account requirements — it simply uses valid, documented methods that Windows already supports.

# How It Works

This project uses a minimal Unattended.xml file that instructs Windows Setup to skip OOBE (Out‑of‑Box Experience) without creating accounts, modifying identity, or altering system behavior.

## Key Principles

### 1. Minimalism
The file contains only the components required to:
- Skip OOBE
- Allow Windows to create the first local administrator naturally
- Preserve the default SID ending in 1000

No scripts, no registry edits, no bypasses.

### 2. Identity Neutrality
Because no account is created in the XML, Windows performs its normal identity initialization.  
This results in:
- A clean local admin account
- No cloud identity injection
- No inherited Microsoft Account or Azure AD remnants

### 3. Online‑Safe Behavior
The template is safe to use while connected to the internet because:
- OOBE never runs
- The Microsoft Account requirement never triggers
- Windows Update behaves normally
- No identity‑related components are activated

### 4. Compliance
This method uses only documented Windows Setup features.  
It does not modify Windows, bypass protections, or exploit vulnerabilities.

TL;DR:
The file uses only official Windows Setup components. It automates OOBE, applies basic defaults, and creates a local account. No scripts, no system changes, no hidden behavior — just documented Microsoft features doing exactly what they’re supposed to.
