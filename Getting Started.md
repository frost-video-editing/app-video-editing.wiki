# Getting Started

## What VideoEditing Does

VideoEditing is a local desktop editor for making crop and timeline changes to a source video. The editor provides a preview before export and uses FFmpeg for the final video processing.

The application does not upload source videos. Input and output files are selected from the local computer.

## Editor Layout

The main editing flow is organized around these areas:

- **Source video**: Select the video to edit.
- **Preview**: Play the source video and inspect the crop overlay.
- **Crop controls**: Enter crop values or switch to interactive crop selection.
- **Timeline**: Move the playhead, set a selection range, and inspect the current segments.
- **Export**: Choose an output path, review the output summary, and start or cancel processing.

The exact arrangement can change as the interface evolves, but the editing order remains the same: load, inspect, select, arrange, and export.

## First Edit

1. Start the application.
2. Select a source video from the local file picker.
3. Wait for the video metadata and preview to become available.
4. Use the preview controls to play or pause the video. The speed control can switch to a slower preview mode.
5. Define a crop if needed. See [[Crop Editing]].
6. Set a timeline range and add or edit segments. See [[Timeline Editing]].
7. Open the export flow and confirm the source, output duration, crop, audio state, and output file names.
8. Choose an output path and start the export.
9. Wait for every output segment to finish before opening the generated files.

## Time Input

The timeline playhead accepts seconds or colon-separated time values:

- `10` means 10 seconds.
- `01:30` means 1 minute and 30 seconds.
- `01:02:05` means 1 hour, 2 minutes, and 5 seconds.

Invalid values are rejected and the previous playhead position is restored.

## Troubleshooting the First Load

If the preview does not become available:

1. Confirm that the source file can be opened by a normal video player.
2. Try selecting the file again.
3. Check that the application has permission to read the source and write to the output folder.
4. Look at the application or Electron console for the detailed error.

Video processing errors should be investigated together with the source format, output path, and the error message reported by FFmpeg.
