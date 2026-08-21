# Exporting Videos

## Export Flow

VideoEditing uses a two-step export flow so the output can be checked before processing starts:

1. Choose or confirm the output path.
2. Review the export confirmation.
3. Check the source name, segment count, output duration, crop values, audio state, and output file names.
4. Start the export.
5. Monitor the overall and per-file progress.
6. Open the output folder after processing completes.

The export button remains unavailable until the required source, timeline, and output settings are ready.

## Export Confirmation

The confirmation dialog reports:

- Source video name.
- Number of timeline segments.
- Total output duration.
- Crop values as percentages and pixels when metadata is available.
- Whether the source contains audio.
- Output directory and generated file names.

When multiple segments are present, files use numbered names based on the selected output name, such as `edited-video-part-01.mp4` and `edited-video-part-02.mp4`.

## Encoding

Crop operations require re-encoding because the image dimensions change. CPU encoding uses H.264 through `libx264`, the `-fast` preset, and CRF 18.

The application attempts to detect supported H.264 hardware encoders automatically:

- NVIDIA hardware encoding.
- Intel hardware encoding.
- AMD hardware encoding.

If no supported hardware encoder is available, the export falls back to CPU encoding.

On systems with four or more CPU cores, up to two timeline segments can be processed concurrently. Encoding threads are divided between concurrent jobs to limit CPU contention.

## Progress and Cancellation

The progress dialog shows:

- Overall percentage, or an indeterminate processing state when a percentage is not available.
- Elapsed time.
- Per-file percentage for each timeline segment.
- A status for each file: waiting, exporting, or complete.

If cancellation is available, select **Cancel Export** and wait for the cancellation request to finish. Do not close the application while cancellation is being processed unless the application is unresponsive.

## Output Resolution

Choose whether to preserve the original output resolution or use the crop's actual resolution. The crop-resolution option can reduce output size and processing time when the result does not need to be upscaled.

## Export Troubleshooting

If export fails:

1. Confirm that the output folder exists and is writable.
2. Choose a shorter range and test with one segment.
3. Check whether the source file can be decoded and previewed.
4. Try CPU encoding if the selected hardware encoder is unavailable or unstable.
5. Record the source format, output path, selected crop, and FFmpeg error for diagnosis.
