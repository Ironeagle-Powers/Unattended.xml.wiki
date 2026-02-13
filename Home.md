🏠 Home (Final Clean Version)
Welcome to the Unattended.xml Wiki
This wiki documents the design, behavior, and purpose of a minimal, identity‑neutral Unattended.xml template.
Its goal is simple: provide a clean, compliant, retail‑aligned Windows installation that avoids identity contamination — without scripts, hacks, or bypasses.
This project gives you:
• 	A minimal, transparent Unattended.xml
• 	A clean local administrator account (SID 1000)
• 	A setup process that works online or offline
• 	A safe, documented way to skip OOBE
• 	Faster installation with normal update behavior
• 	A fully editable template you can adapt to your needs
Use the sidebar to explore each topic.

TL;DR
This project provides a clean, safe, minimal Unattended.xml that automates Windows Setup using only documented Windows features.
It skips OOBE, allows Windows to create the first local admin naturally, and gets you to the desktop faster — with no hacks, no tweaks, and no risky behavior.

Why It Works Online
Most guides recommend staying offline to avoid being forced into a Microsoft Account.
This project takes a different approach.
The Key Insight
Windows only forces a Microsoft Account during OOBE.
If OOBE never runs, the requirement never appears — even when online.
Why This Template Is Safe Online
• 	It does not create accounts
• 	It does not trigger identity pipelines
• 	It does not modify system behavior
• 	It does not use bypass scripts
• 	It does not interfere with Windows Update
Windows Setup simply:
1. 	Skips OOBE
2. 	Creates the first local admin (SID 1000)
3. 	Proceeds to the desktop
All while connected to the internet.
Benefits of Staying Online
• 	Faster installation (updates apply early)
• 	Driver metadata downloads normally
• 	No identity contamination
• 	No cloud enrollment

How It Works
This project uses a minimal Unattended.xml file that instructs Windows Setup to skip OOBE without creating accounts or altering system behavior.
Key Principles
1. Minimalism
The file includes only what is required to:
• 	Skip OOBE
• 	Allow Windows to create the first local administrator
• 	Preserve the default SID ending in 1000
No scripts. No registry edits. No bypasses.
2. Identity Neutrality
Because the XML does not create an account, Windows performs its normal identity initialization.
This results in:
• 	A clean local admin account
• 	No cloud identity injection
• 	No inherited Microsoft Account or Azure AD remnants
3. Online‑Safe Behavior
The template is safe to use online because:
• 	OOBE never runs
• 	The Microsoft Account requirement never triggers
• 	Windows Update behaves normally
• 	No identity‑related components activate
4. Compliance
This method uses only documented Windows Setup features.
It does not modify Windows, bypass protections, or exploit vulnerabilities.

Where to Go Next
• 	How It Works — Architectural overview
• 	Why It Works Online — Identity‑safe behavior explained
• 	A Different Approach — Philosophy and comparison
• 	FAQ — Common questions
• 	Troubleshooting — Fixes for unexpected behavior
• 	Advanced Notes — Deeper technical understanding

✔️ This is the version you should paste into your Wiki.
If you want, I can now:
• 	build the A Different Approach page
• 	build the How It Works page
• 	build the Works Online page
• 	build the FAQ
• 	build the Troubleshooting page
• 	or help you restructure the sidebar
Just tell me which page you want next.

⚠️ Important: The unattend.xml must specify a valid username for the local administrator account. If you copy this template and leave the username blank or set to Null, Windows will either fail setup or prompt for manual input, breaking unattended installation. Double-check username values before use!