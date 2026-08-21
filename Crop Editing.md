# Crop Editing

## Crop Model

Crop values describe how much is removed from each edge of the source frame:

- **Left**: pixels or percentage removed from the left edge.
- **Top**: pixels or percentage removed from the top edge.
- **Right**: pixels or percentage removed from the right edge.
- **Bottom**: pixels or percentage removed from the bottom edge.

The export confirmation shows both the percentage values and their pixel equivalents when source dimensions are available.

## Interactive Crop Selection

1. Load a source video.
2. Enable crop selection in the crop controls.
3. Drag across the preview to define the crop area.
4. Release the pointer to commit the draft selection.
5. Inspect the crop overlay and preview the result.
6. Adjust the numeric values when exact boundaries are required.

The preview displays the current crop separately from a draft selection. This makes it possible to inspect a new selection before it replaces the current crop.

## Preview Behavior

The crop overlay is positioned against the displayed video viewport, so the selection follows the video's aspect ratio even when the preview is resized. When crop preview mode is locked, the preview shows the cropped area while the crop controls remain available for further editing.

Use the playback controls to inspect different parts of the source. Use the timeline playhead when you need to move to an exact time.

## Resolution Choice

The export settings provide a choice between:

- **Keep original resolution**: Preserve the source output dimensions and fit the cropped image into that resolution.
- **Use crop resolution**: Export at the actual dimensions of the crop.

Using the crop resolution can reduce processing time and file size when upscaling is unnecessary. Keeping the original resolution is useful when downstream workflows expect a fixed frame size.

## Re-encoding

A crop changes the image in every affected frame, so crop exports require video re-encoding. This is different from a simple stream copy and may take longer than a cut without visual changes.

For CPU encoding, the application uses H.264 through `libx264` with the `-fast` preset and CRF 18. Hardware encoder selection is automatic when a supported NVIDIA, Intel, or AMD H.264 encoder is available.

## Crop Checklist

Before exporting, verify:

- The crop does not remove important content.
- The preview shows the intended area at several timestamps.
- The resolution choice matches the next editing or publishing step.
- The export confirmation reports the expected crop percentages and pixel dimensions.
