# Cost Distance

## Purpose and signature

Computes the least accumulated movement cost from one or more source cells:
`CostDistanceOps.costDistance(sourceMask, friction[, includeBackLinks, captureTrace])`.

## Inputs and outputs

- `sourceMask`: every finite, non-NoData, non-zero cell is a source.
- `friction`: positive finite movement cost per world unit. NoData cells are
  barriers. Both rasters must have identical grid geometry.
- Output: a float raster of least accumulated costs. The optional result form
  may also contain a D8 backlink raster and an `AlgorithmTrace`.

For adjacent cells, edge cost is the distance between their centers multiplied
by the arithmetic mean of their friction values. Cardinal moves use one cell
size; diagonal moves use `sqrt(2) * cellSize`. Multiple sources start at cost
zero. The Dijkstra frontier is a binary heap over primitive arrays with
decrease-key and deterministic row-major tie-breaking.

## Pseudo-code

```text
set every distance to infinity
insert each valid source with distance zero
while the frontier is not empty:
    remove the cell with least tentative distance
    finalize its cost and, when requested, its event time
    for each in-bounds 8-neighbor:
        skip barriers and finalized cells
        edgeCost = centerDistance * mean(endpoint friction)
        if currentDistance + edgeCost improves neighbor:
            update neighbor distance and backlink toward current cell
            decrease its heap key or insert it
normalize recorded finalization ranks to [0, 1]
```

## Complexity

Time is `O((V + E) log V)` with at most eight edges per cell; auxiliary
distance, heap, and position arrays use `O(V)` memory. Requested backlinks and
event times each add one float per cell. The no-trace overload allocates no
event-time raster and performs no event-time writes.

## Edge cases

NoData friction blocks movement. A source on a barrier is ignored, and the
operation fails if no source is on traversable friction. Valid friction must
be positive and finite. Unreachable cells remain NoData. Candidate costs that
overflow double precision are not enqueued; accumulated costs finalized above
the float output range fail explicitly. Trace times mark Dijkstra
finalization order, not equal-duration simulation steps; ties are broken by
row-major index. Large traces can have equal normalized float times due to
float precision.

## GUI exposure

The future Analysis panel exposes “Cost distance” with source and friction
layers, and can request animated event-time display and backlinks.
