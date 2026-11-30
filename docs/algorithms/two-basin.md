# Two-Basin Surface

## Purpose

Generate a smooth terrain surface with two Gaussian depressions.

## Inputs and outputs

- Inputs: positive width and height.
- Output: a unit-cell raster with a base elevation of 100 and two depressions
  of depth 70.

## Parameters

Width and height determine the grid. Basin centers lie at one-third and
two-thirds of the horizontal span and at the vertical midpoint. The Gaussian
standard deviation is `max(1, min(width, height) / 6)`.

## Explanation

For each cell, two Gaussian weights are calculated from the basin centers.
Their sum is multiplied by the depth and subtracted from the base elevation.

## Pseudo-code

```text
place two centers at x = (width - 1) / 3 and 2 * (width - 1) / 3
for each cell:
    weight = gaussian distance to first center
           + gaussian distance to second center
    value = 100 - 70 * weight
return raster
```

## Complexity

- Time: O(width × height).
- Memory: O(width × height) for the output raster.

## Edge cases

- Non-positive dimensions are rejected.
- Small dimensions may cause the two depressions to overlap.
- Values are finite; the surface can dip below zero where the two basins overlap.

## GUI exposure

The current GUI has no synthetic-surface controls; a future sample-data menu
can offer “Two Basins”.
