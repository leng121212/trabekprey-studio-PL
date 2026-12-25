# Trabekprey Studio — Official Auto-Update & Releases

**Latest Version:** `v1.2.0`  
**Installer:** [Trabekprey_Studio_v1.2.0_Setup.exe](https://github.com/leng121212/trabekprey-studio-PL/releases/download/v1.2.0/Trabekprey_Studio_v1.2.0_Setup.exe)  
**SHA-256:** `20aecc1faeffab231e1a56ea6dd46a51abd005102825fcb45e905104f0f00c11`  
**Updated:** `2026-12-25T10:48:01Z`

## Release Notes
Trabekprey Studio v1.2.0:
- Added new Story Fairy Tales style (14 HD 16:9 backgrounds + 87 transparent character sprites + 20 procedural motions, 12 expressions, 16 props) — total 52 BG & 245 Sprites
- Added AI SVG Cartoon style (Qwen-SVG inspired), animated YouTube-style opening thumbnails with 26 offline Khmer fonts & right-click editor
- Added compact 3-track stage audio mixer (Background / Effect / Voice) & interactive Mouth Move/Resize Editor
- Upgraded universal audio-subtitle sync (2-pass silence refinement + cumulative DP anchor) & strict single-speaker lip-sync gating
- Cleaned stray sprite artifacts, calibrated all Fairy Tales mouths, swapped non-speaking ft_*_talk listeners to closed-mouth *_stand poses, and fixed natural cavity modulation for pre-open smiles
- Expanded duration selector up to 60 minutes (1 hour) & auto-split Google (1 voice) scripts into small 2–3 minute parts with batch upload & auto-merge
- Removed closing moral/educational lecture lines automatically from prompts, samples, and parsed scripts

## Auto-Update
Trabekprey Studio checks `version.json` automatically on startup and whenever users click **🔄 Update Version** inside the app.
