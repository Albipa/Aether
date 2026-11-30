# D8 Flow Direction

## Purpose and signature

Assigns one downslope direction per cell:
`HydrologyOps.flowDirection(Raster elevation)`.

## Inputs and output

Use a depression-filled elevation raster where possible. Output NoData is
`-9999`; valid direction values use ESRI bit codes:

| Code | Direction |
|---:|---|
| 1 | E |
| 2 | SE |
| 4 | S |
| 8 | SW |
| 16 | W |
| 32 | NW |
| 64 | N |
| 128 | NE |
| 0 | sink or outlet |

## Explanation and pseudo-code

The steepest positive drop per cell distance wins; ties use the fixed order
E, SE, S, SW, W, NW, N, NE. Flat routing uses multi-source breadth-first
search: downhill cells and boundary/NoData-adjacent cells seed the search,
which routes equal-height cells toward the nearest seed. An enclosed flat
without an outlet remains code 0.

```text
for each valid cell:
    choose steepest strictly lower D8 neighbor; keep first direction on ties
    mark cells with a downhill direction as flat-routing seeds
mark unresolved valid boundary and NoData-adjacent cells as sink seeds
breadth-first search across equal-height neighbors:
    assign each new cell toward the already visited neighbor
write 0 for remaining closed-flat sinks
```

## Complexity

Time O(n), auxiliary memory O(n). Direction codes are stored exactly as float
values; no per-cell objects or recursion are used.

## Edge cases

NoData is preserved. A flat border cell with no lower neighbor is a sink;
internal NoData-adjacent flats route toward the NoData outlet. The fixed neighbor
and seed ordering makes results deterministic.

## GUI exposure

The future Hydrology panel exposes “D8 flow direction” and a legend for the
direction codes.
