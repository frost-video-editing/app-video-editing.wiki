# VideoEditing

VideoEditing is a desktop video editor for local crop, trim, and timeline editing. It is built with Electron, React, and FFmpeg.

Source videos stay on the local computer. The application does not require cloud uploads or remote video processing.

## Documentation

- [[Getting Started]] - Load a source video and understand the editor layout.
- [[Crop Editing]] - Select, preview, and export a crop area.
- [[Timeline Editing]] - Select ranges, build segments, and reorder the timeline.
- [[Exporting Videos]] - Review output settings, encoding, progress, and cancellation.
- [[Settings and Shortcuts]] - Configure audio and resolution behavior and use keyboard controls.
- [[Development]] - Install dependencies, run the app, build releases, and understand the project structure.

## Feature Summary

- Local video preview and playback controls.
- Crop selection with interactive and numeric controls.
- Timeline trimming and segment arrangement.
- Separate MP4 output for each timeline segment.
- Audio volume and normalization controls.
- Automatic NVIDIA, Intel, and AMD H.264 hardware encoder detection.
- CPU encoding fallback and detailed export progress.

## Privacy and License

VideoEditing is designed for local processing. Video files remain on the user's computer and are not sent to a remote service by the application.

The application is free for personal and commercial use. Commercial use requires contacting the author and developer. See the repository's [LICENSE](https://github.com/frost-video-editing/app-video-editing/blob/main/LICENSE) file for details.
