# Sea-Connected Flood

## Purpose and signature

Finds terrain cells connected to raster-edge sea seeds below a selected water
level: `RegionOps.floodFromSea(dem, waterLevel, connectivity, captureTrace)`.
`RegionOps.floodFromSeeds(...)` provides the same operation from explicit seed
cells.

## Inputs and outputs

Valid DEM cells at or below `waterLevel` can be flooded; NoData cells block
connectivity. In the sea form, every valid raster-edge cell at or below the
level is a seed. In the explicit-seed form, seeds above the level are ignored,
while out-of-bounds and NoData seeds are rejected. The output is one for wet,
zero for dry, and NoData for invalid DEM cells.

## Explanation and pseudo-code

This is a connectivity flood, not a threshold. A minimax priority represents
the lowest water elevation required to reach a cell along a path. Thus a low
inland basin stays dry while its connecting wall is above the requested water
level. The primitive-array priority queue orders by spill elevation, then
row-major cell index. Trace event times are normalized queue-pop ranks, so
cells are exposed in priority order without storing intermediate rasters.

```text
initialize all valid cells as dry
for each valid seed with elevation <= waterLevel:
    spill[seed] = elevation[seed]
    insert seed into min-priority queue
while queue is not empty:
    pop the cell with least spill elevation
    mark it wet and record its event rank
    for each in-bounds neighbor:
        candidate = max(current spill, neighbor elevation)
        if neighbor is valid and candidate <= waterLevel:
            if candidate improves its known spill:
                update spill and insert/decrease neighbor
normalize event ranks to [0, 1]
```

## Complexity

For `V` cells and at most eight neighbors, time is `O(V log V)` and the
priority, position, and heap arrays use `O(V)` memory. The output and optional
event-time rasters each use `O(V)` memory.

## Edge cases

An empty set of eligible seeds returns an all-dry mask (with NoData preserved).
NoData blocks travel. 4- and 8-connectivity can produce different coast-to-
basin connections. A one-cell flood has event time zero; dry cells have NoData
event times. Equal spill priorities are resolved by row-major index.

## GUI exposure

The future Analysis panel exposes “Sea-level flood” with water level,
connectivity, seed mode, and event-trace animation controls.
