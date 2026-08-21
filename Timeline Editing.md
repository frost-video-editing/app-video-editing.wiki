# Timeline Editing

## Timeline Concepts

The timeline is represented as an ordered list of segments. Each segment points to a start and end range in the source video. The exported result follows the order shown in the timeline rather than the original source order.

The timeline provides three related positions:

- **Playhead**: The current preview position.
- **Selection start**: The beginning of the range being edited.
- **Selection end**: The end of the range being edited.

The timeline also displays the total duration and the duration of each segment.

## Selecting a Range

1. Move the playhead by clicking or dragging on the timeline track.
2. Adjust the selection start and end handles.
3. Click an existing segment to select its full range.
4. Enter an exact playhead time when frame-level navigation by approximate position is not enough.

The selection start cannot move past the selection end, and the selection end cannot move before the selection start.

## Editing Segments

Use the timeline actions to work with the selected range:

- **Cut or add**: Create a segment from the selected range.
- **Delete**: Remove the selected segment from the composition.
- **Copy**: Copy a segment for reuse.
- **Paste**: Insert a copied segment into the timeline.
- **Move earlier**: Move the selected segment one position toward the beginning.
- **Move later**: Move the selected segment one position toward the end.

The move actions are disabled at the corresponding boundary. For example, the first segment cannot be moved earlier and the last segment cannot be moved later.

## Ordering and Export

Timeline order is independent from source-video order. This makes it possible to remove unwanted sections and repeat or rearrange useful sections before export.

Each timeline item is exported as a separate MP4 file. The output file list is generated from the selected output name and receives numbered `-part-XX` suffixes when there is more than one segment.

## Practical Workflow

For a simple highlight reel:

1. Load the full source video.
2. Move to the start of a useful section.
3. Set the selection start and end around that section.
4. Add the selection to the timeline.
5. Repeat for the remaining sections.
6. Reorder the segments as needed.
7. Review the output file list before exporting.

For a single trimmed clip, create one segment and confirm that its start and end values match the desired range.

## Timeline Checklist

Before export, verify:

- Every unwanted section has been removed.
- Segments appear in the intended order.
- No segment has an accidental zero-length or very short range.
- The total output duration is what you expect.
- The output file count matches the number of timeline segments.
