# Algorithm trace playback

## Purpose and signature

`AlgorithmTracePlayback.frame(trace, time[, trailingDuration])` turns a
normalized event-time raster into a glowing progress frame.

## Inputs and outputs

- **Inputs:** an `AlgorithmTrace` whose event times are normalized to `[0, 1]`,
  animation time in `[0, 1]`, and an optional positive trailing duration.
- **Output:** an intensity raster containing finalized cells; not-yet-finalized
  and result-NoData cells remain NoData.

## Parameters

- `time`: current normalized animation time.
- `trailingDuration`: normalized time over which brightness falls from 1 to
  0.2; defaults to 0.3.

## Explanation and pseudo-code

Cells appear when their event time is less than or equal to the current time.
The newest cells stay brightest, while older finalized cells fade to a dim
floor, creating a visible glowing wavefront without storing full snapshots.

```text
for each cell:
    if result or event time is NoData or eventTime > time:
        output NoData
    else:
        age = time - eventTime
        fade = min(1, age / trailingDuration)
        output = 1 - 0.8 * fade
```

## Complexity

Time and output storage are both `O(W*H)` per frame.

## Edge cases

- Equality at the event time is visible.
- Time outside `[0, 1]` and non-positive trailing duration are rejected.
- Unreachable cells stay transparent.
- At time 0, only cells finalized at normalized time 0 are shown.

## GUI exposure

The operation-story player uses the intensity raster with the glow renderer to
animate Dijkstra, flooding, viewshed, and region-growing traces.
