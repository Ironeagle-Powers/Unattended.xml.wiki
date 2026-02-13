FAQ – Ironeagle-Powers Unattended.xml

This page addresses the most common questions about the minimal Unattended.xml template and its behavior during Windows Setup.

General Questions

Does this file create any accounts?
No. The XML does not create users. Windows naturally creates the first local administrator during setup, resulting in a clean SID ending in 1000.

Does this bypass Microsoft Account requirements?
No. Nothing is bypassed. The Microsoft Account requirement only appears during OOBE. This template skips OOBE entirely, preventing the prompt.

Is this safe to use online?
Yes. Because OOBE is never executed, the Microsoft Account requirement never triggers — even when connected to the internet. Windows Update, driver installation, and metadata downloads work normally.

Does this modify Windows?
No. It uses only documented Windows Setup components:

No registry edits

No scripts

No hacks

No provisioning packages

Does this debloat Windows?
No. This project is not a debloat tool; it does not remove or alter system components.

Does this activate Windows?
No. The public version contains no product keys and performs no activation.

Purpose and Use Cases

Who is this for?

Users seeking a clean, identity-neutral Windows installation

People inheriting or repurposing devices

Anyone who wants a retail-aligned baseline without cloud identity

Users who want a predictable SID 1000 local admin

Who is this NOT for?

Enterprise deployments

Autopilot / Azure AD join scenarios

Debloat scripts or system modding tools

Automated provisioning systems

Anyone needing custom user creation or domain join

Behavior and Technical Details

Why does this work online?
OOBE is the only stage that enforces Microsoft Account sign-in. Skipping OOBE removes the requirement entirely.

Why is minimalism important?
Adding components such as:

User creation

Scripts

Registry edits

Debloat routines

Provisioning packages

…can trigger identity pipelines or break online behavior. Minimalism ensures a clean, predictable install.

Why is the SID 1000 important?
SID 1000 is the default first local administrator. It indicates a clean, identity-neutral baseline with no inherited accounts.

Troubleshooting

Windows still shows OOBE

Ensure the XML was applied correctly.

File name: autounattend.xml in the USB root

USB formatting: FAT32 recommended

XML syntax is valid

Windows asks for a Microsoft Account

Check that OOBE did not run:

File is in the correct location

XML is not corrupted

No other automation tools interfere

Setup ignores the file
Common causes:

Wrong filename or directory

Modified ISO altering setup behavior

XML formatting errors

Install created a user with SID 1001+

Ensure no scripts or provisioning packages are present, and no OEM automation runs.

Why It Works Online

Most guides suggest staying offline during installation to avoid Microsoft Account prompts. This project takes a different approach:

Key Insight:
Windows only enforces Microsoft Account sign-in during OOBE. If OOBE never runs, the requirement never appears — even when online.

Why This Template is Safe Online:

No accounts are created

Identity pipelines are never triggered

System behavior is untouched

No bypass scripts are executed

Windows Update works normally

Windows Setup simply:

Skips OOBE

Creates the first local admin (SID 1000)

Proceeds to the desktop

All while connected to the internet.

Benefits of Staying Online:

Faster installation (cumulative updates apply early)

Driver and metadata downloads work as expected

No identity contamination

No cloud enrollment required