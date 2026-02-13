# Why It Works Online

Most guides recommend staying offline during Windows installation to avoid being forced into a Microsoft Account.  
This project takes a different approach.

## The Key Insight
Windows only forces a Microsoft Account during OOBE.  
If OOBE never runs, the requirement never appears — even when online.

## Why This Template Is Safe Online
- It does not create accounts
- It does not trigger identity pipelines
- It does not modify system behavior
- It does not use bypass scripts
- It does not interfere with Windows Update

Windows Setup simply:
1. Skips OOBE
2. Creates the first local admin (SID 1000)
3. Proceeds to the desktop

All while connected to the internet.

## Benefits of Staying Online
- Faster installation (cumulative updates apply early)
- Driver metadata downloads normally
- No identity contamination
- No cloud enrollment

