# Connected Components

## Purpose and signature

Assigns an integer label to every connected nonzero foreground component:
`RegionOps.labelComponents(foreground, connectivity, captureTrace)`.

## Inputs and outputs

Finite, non-NoData, nonzero cells are foreground; zero cells are background,
and NoData remains NoData. Values are not compared when joining neighbors, so
adjacent nonzero classes belong to the same component. `Connectivity.FOUR`
joins edge-sharing cells; `Connectivity.EIGHT` also joins diagonal cells.
Labels start at one and are assigned in row-major component seed order.

## Explanation and pseudo-code

The implementation scans for the next unlabelled foreground cell and performs
an iterative breadth-first traversal. The optional event-time raster records
the order in which foreground cells are visited.

```text
initialize labels to zero on valid cells and NoData elsewhere
for each cell in row-major order:
    if cell is nonzero foreground and not labelled:
        assign next component ID
        enqueue cell
        while queue is not empty:
            dequeue cell
            for each in-bounds neighbor under requested connectivity:
                if neighbor is valid, nonzero, and unlabelled:
                    assign this component ID and enqueue neighbor
normalize visitation ranks to [0, 1] when tracing
```

## Complexity

Time is `O(V)` and auxiliary memory is `O(V)` for the queue. The labels raster
uses `O(V)` storage; tracing adds one event-time raster.

## Edge cases

Zero and NoData are never labeled. Diagonal-only contact forms separate
components under 4-connectivity and one component under 8-connectivity.
Traversal is iterative and does not recurse. Labels are float raster values;
the implementation rejects component counts beyond exact float integer
precision.

## GUI exposure

The future Analysis panel exposes “Connected components” with foreground
mask and 4-/8-connectivity options.
