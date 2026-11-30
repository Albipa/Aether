# Algorithm Trace

## Purpose and signature

`AlgorithmTrace` retains a primary result raster and a same-grid event-time
raster. `isVisibleAt(col, row, time)` tests whether a cell's event has occurred
by normalized time `time`.

## Inputs and outputs

The event-time raster stores normalized values from zero to one; NoData marks
cells that were not finalized. The trace also stores an algorithm label and
the number of finalized cells. The rasters are held by reference to avoid
full-raster copies, so callers should treat them as read-only after construction.

## Pseudo-code

```text
for each cell finalized by the algorithm:
    eventTime[cell] = finalization rank
after processing:
    normalize ranks to [0, 1]
for a frame at time t:
    show cells whose eventTime is not NoData and eventTime <= t
```

## Complexity

Creating the trace object uses `O(1)` additional memory. Frame visibility
queries take `O(1)` per cell; rendering a full frame requires one raster scan.
The algorithm that creates the event-time raster owns its `O(V)` storage.

## Edge cases

Time must be finite and in `[0, 1]`; out-of-bounds cell coordinates are
rejected by the raster. NoData events are never visible. A one-step trace
normalizes its single event to zero.

## GUI exposure

The future timeline control evaluates event-time cells at its current
normalized playhead position without retaining raster snapshots.
