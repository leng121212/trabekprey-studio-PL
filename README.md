# Trabekprey Studio — Official Auto-Update & Releases

**Latest Version:** `v1.2.1`  
**Installer:** [Trabekprey_Studio_v1.2.1_Setup.exe](https://github.com/leng121212/trabekprey-studio-PL/releases/download/v1.2.1/Trabekprey_Studio_v1.2.1_Setup.exe)  
**SHA-256:** `226538819b3e13fd79e107d9f36d5c74ea0a65b90415f87a3e10bf32b0853000`  
**Updated:** `2026-12-25T11:33:05Z`

## Release Notes
Trabekprey Studio v1.2.1 (Auto-Update Fix):
- Fixed critical auto-update bug where silent installer aborted before updating (removed taskkill /T that could kill the child Setup.exe process tree)
- Added 1.8s independent PowerShell delayed installer launcher so Electron exits completely and releases all file locks before updating
- Added exact download size & SHA-256 integrity checks before running the installer
- Passes /DIR=<current install dir> so custom-folder installs update in place
- Includes all v1.2.0 features (Story Fairy Tales 14 BG / 87 Sprites, AI SVG Cartoon, 26 Khmer fonts, 3-track mixer, Mouth Editor, single-speaker lip-sync, 60m duration, 2–3m Google TTS chunking, no moral endings)

## Auto-Update
Trabekprey Studio checks `version.json` automatically on startup and whenever users click **🔄 Update Version** inside the app.
