# Asset Vault

This project was built with assistance from GPT-6

Asset Vault is a Windows desktop library for organizing assets from multiple Unity projects. It uses Electron, React, Three.js, and a local JSON catalog stored in Electron's application-data folder.

<img width="2557" height="1386" alt="image" src="https://github.com/user-attachments/assets/0583ae96-eeaf-4a20-9d0e-fcf8e7aae03d" />


## Features

- Add individual Unity project folders or scan a parent folder for Unity projects.
- Clone public GitHub repositories with Git; repositories are cloned into a folder you choose.
- Browse and search models, images, audio, and source files across projects.
- Render at most 48 asset cards at a time, with pagination for large libraries.
- Filter file names and extensions with a case-insensitive regular expression (for example `\.(fbx|obj)$`).
- Preview FBX, OBJ, glTF, and GLB models in an interactive 3D viewer. Zoom scales to model size; double-click to reset the view. Embedded FBX/glTF animations can be played; OBJ is static.
- Preview `.blend` files by exporting them to a cached glTF preview with Blender.
- Zoom into images and select frames from sprite sheets; play audio; inspect syntax-highlighted scripts.
- Add tags, favorites, and named collections. The catalog and organization metadata remain local to this computer.
- Select multiple assets to archive them out of normal browsing/search, or restore them from the Archived tab.
- Customize the dark or light theme, including primary/secondary accents, backgrounds, panel surfaces, and font colors in Settings.

## Requirements

- Windows 10 or later.
- Node.js 20+ and npm for development.
- Git installed and available on `PATH` to clone public repositories.
- Blender installed for `.blend` previews. Open Settings from the left activity bar to select `blender.exe`.

## Run locally

```powershell
npm install
npm run dev
```

The development script launches Vite and Electron together. To build a Windows installer:

```powershell
npm install
npm run dist:win
```

The NSIS installer is written to `release\Asset Vault-0.2.0-Setup.exe`. Run it to install Asset Vault; the installer lets you choose the install directory. The installer is not code-signed, so Windows may show a SmartScreen warning.

## Update an existing installation

1. Close Asset Vault.
2. Obtain the new `Asset Vault-0.2.0-Setup.exe` installer from the release's `release` folder.
3. Run the installer and follow the prompts. Keep the existing installation; do not uninstall first.

The installer uses the same application ID, so it updates the existing install. Your project list, tags, favorites, archive state, and preferences are stored separately in the current Windows user's application data and are not removed by an app update. To build an update yourself, use the build instructions above; bump `version` in `package.json` for each release.

To build only the renderer without packaging an installer, run `npm run build`.

## Notes

- Unity projects are indexed locally; this app does not upload project files.
- The scanner indexes supported files under each project's `Assets` folder and skips common generated folders such as `Library`, `Temp`, and `Build`.
- GitHub support is for public repositories over HTTPS. Cloning is performed by the system Git executable.
- Blender previews are generated on first view and cached in the app's local data folder. Changes to a `.blend` file produce a new preview cache entry.
- Supported image previews: PNG, JPEG, WebP, GIF, BMP, and TIFF. Supported audio previews: WAV, MP3, OGG, M4A, FLAC, and AIFF.
