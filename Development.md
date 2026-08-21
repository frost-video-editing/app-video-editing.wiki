# Development

## Requirements

- Node.js and npm.
- A desktop environment supported by Electron.
- FFmpeg and FFprobe runtimes supplied through the project dependencies.

The application is primarily a desktop Electron application with a React renderer. Video processing is performed by the Electron side using local FFmpeg processes.

## Install and Run

From the repository root:

```bash
npm install
npm run dev
```

`npm run dev` starts the Vite development server and launches Electron after the renderer is available.

To start the packaged-style Electron entry point directly:

```bash
npm run start
```

Use the development command during UI work so renderer changes can be rebuilt quickly.

## Useful Commands

| Command | Purpose |
| --- | --- |
| `npm run react:start` | Start the Vite renderer server. |
| `npm run react:build` | Build the renderer into `dist`. |
| `npm run dev` | Start Vite and Electron together. |
| `npm run start` | Launch Electron. |
| `npm run dist:dir` | Build an unpacked desktop distribution. |
| `npm run dist:win` | Build a Windows x64 installer. |
| `npm run dist:win32` | Build a Windows ia32 installer. |
| `npm run dist:win:all` | Build Windows x64 and ia32 installers. |
| `npm run dist:mac:all` | Build macOS x64 and arm64 packages on macOS. |
| `npm run android:sync` | Build the renderer and synchronize Capacitor Android files. |

Release commands run a renderer build before packaging. Packaged output is written under `release`.

## Project Structure

- `src/main.jsx`: React renderer entry point.
- `src/VideoEditorApp.jsx`: Main editor orchestration and application state.
- `src/components/`: Preview, crop, timeline, export, settings, and log UI components.
- `src/hooks/`: State and behavior hooks for crop, preview, timeline editing, export, and shortcuts.
- `src/lib/`: Timeline operations, crop calculations, editor history, logging, and FFmpeg-related helpers.
- `src/styles/`: Renderer styles.
- `Desktop/electron/main.js`: Electron main process and local file/export integration.
- `Desktop/electron/preload.cjs`: Secure bridge between the renderer and Electron APIs.
- `build/icons/`: Application icons used by packaging.

Keep renderer-only code in `src` and Electron filesystem or process integration behind the main-process/preload boundary.

## Build Configuration

`package.json` contains the Electron Builder configuration. The product name is `VideoEditing`, and the desktop application ID is `com.frost.videoeditor`.

Windows builds target NSIS installers for x64 and ia32. macOS builds target x64 and arm64 packages. Native modules and FFmpeg binaries are unpacked from the application archive where required by Electron.

## Debugging

When debugging an export failure, capture:

- The operating system and architecture.
- The source video container and codec if known.
- Crop and timeline settings.
- Selected output resolution behavior.
- Whether hardware encoding was selected.
- The complete FFmpeg or Electron error message.

For UI loading failures, show a user-friendly message in the application and retain the detailed error in the developer console or application log.

## Contribution Checklist

Before submitting a change:

1. Run the renderer build with `npm run react:build`.
2. Test loading a source video and preview playback.
3. Test crop selection and numeric crop values.
4. Test timeline selection, ordering, and export.
5. Test export cancellation when the operation is long enough to observe.
6. Check both normal and error states in the UI.
