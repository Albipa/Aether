# Flow Accumulation

## Purpose and signature

Counts upstream contributing cells:
`HydrologyOps.flowAccumulation(Raster flowDirection)`.

## Inputs and outputs

Input values must be D8 bit codes from the flow-direction table or zero for a
sink. Each valid cell contributes one to its own accumulation. Output is NoData
where direction is NoData.

## Explanation and pseudo-code

Build each cell's downstream edge and its incoming-edge count. A topological
queue starts at cells with no incoming edges; each popped cell adds its
accumulation to its downstream neighbor.

```text
initialize accumulation to 1 for valid cells
count incoming D8 edges and queue cells with zero incoming edges
while queue is not empty:
    pop a cell
    add its accumulation to its downstream cell, if valid
    decrement downstream incoming count; enqueue when it reaches zero
if processed count differs from valid-cell count: reject the cycle
```

## Complexity

Time O(n), auxiliary memory O(n). This iterative topological approach avoids
recursion and stack overflow on large rasters.

## Edge cases

Zero directions are sinks. Directions leaving the raster or pointing into
NoData terminate at the current cell. Invalid codes and cyclic networks are
rejected. Float accumulations can lose integer precision above 2²⁴.

## GUI exposure

The future Hydrology panel exposes “Flow accumulation” as a continuous raster.
