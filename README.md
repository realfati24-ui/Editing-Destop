# Jayden Edit PC

Desktop video editor starter for Windows 10/11 x64. Built with Electron + React + TypeScript + Vite. FFmpeg is provided by `ffmpeg-static` for the initial video export path.

## Implemented in this starter
- Windows desktop shell with isolated preload bridge (no renderer Node access).
- Import local video, image, and audio assets through the native file picker.
- Media library and timeline clip insertion.
- Preview for video and image clips, playback controls, timeline seek.
- Multi-row timeline, clip selection, clip position/duration editing, split and delete.
- Save/open `.jedit` project JSON files.
- MP4 export for sequential video clips using bundled FFmpeg (1080p, 30 fps, H.264).

## Important current limitations
This is a working foundation, not yet a full professional NLE. Current export renders video clips sequentially; it does not yet mix audio tracks, render still images/text/effects/transitions, or preserve timeline gaps. Some inspector controls are visual placeholders. Undo/redo, waveform generation, keyframe graph editor, GPU compositing, proxies, and 4K export are future milestones. The preview is browser media playback and codec support depends on Electron/Windows.

## Requirements
- Windows 10/11 64-bit
- Node.js 20 LTS or newer
- Git (optional, for GitHub upload)

## Run in development
1. Install Node.js LTS from https://nodejs.org/ and restart the terminal.
2. Extract this folder.
3. Open the extracted `JaydenEdit-PC` folder in VS Code.
4. Open Terminal in VS Code and run:

```bash
npm install
npm run dev
```

## Build Windows installer
```bash
npm install
npm run build
```
The NSIS installer is created in `release/` as `Jayden-Edit-Setup-1.0.0.exe`.

## Upload to GitHub
Create a new empty repository named `Jayden-Edit-PC` on https://github.com/new. Do not add a README/license/gitignore on GitHub because this folder already contains them. Then run these commands in the project folder (replace YOUR_USERNAME):

```bash
git init
git add .
git commit -m "Initial Jayden Edit PC desktop app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/Jayden-Edit-PC.git
git push -u origin main
```

Do not upload `node_modules/` or `release/`; `.gitignore` excludes them. Never put GitHub passwords or access tokens in source files.

## Suggested milestones
1. Stabilize project save/reopen and media relinking.
2. Real audio playback/mixer and waveform rendering.
3. Multi-track compositing and gap-aware timeline rendering.
4. Text/shape overlays, transitions, effects, and keyframe interpolation.
5. Undo/redo history, autosave/recovery, proxy/cache manager.
6. Export queue, presets, 1440p/4K, progress and cancellation.
7. Automated tests and signed Windows installer.
