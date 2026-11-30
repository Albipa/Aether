# Least-Cost Path

## Purpose and signature

Reconstructs a path from a target cell to the source used by a Dijkstra
cost-distance result: `CostDistanceOps.leastCostPath(backLinks, targetCol,
targetRow)`.

## Inputs and outputs

The input is the optional backlink raster from cost distance. Its D8 codes point
from each reached cell toward its predecessor. Code zero marks a source. The
output is a path mask: one on the target-to-source path, zero on other reached
cells, and NoData on barriers and unreachable cells.

## Pseudo-code

```text
validate target is reached
initialize output to zero on reached cells and NoData elsewhere
current = target
repeat:
    mark current as part of path
    if current backlink is zero: return output
    move to the neighbor indicated by current backlink
    reject out-of-bounds, NoData, invalid, or cyclic backlink chains
```

## Complexity

Initialization scans `V` cells, then path traversal visits at most `V` cells.
Time is `O(V)` and output memory is `O(V)`.

## Edge cases

A target outside the raster is rejected. NoData or unreachable targets are
rejected. Invalid direction codes, links leaving the raster, links entering
NoData, and cyclic chains produce an explicit `IllegalArgumentException`.

## GUI exposure

The future Analysis panel exposes “Least-cost path” after selecting a
cost-distance backlink layer and a target cell.
