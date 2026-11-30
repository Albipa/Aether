# Cone Surface

## Purpose

Generate a simple radial peak for visualization and spatial-operation tests.

## Inputs and outputs

- Inputs: positive width and height.
- Output: a unit-cell raster whose peak is centered and has height 100.

## Parameters

Width and height determine the grid; no other parameters are required.

## Explanation

Each cell is assigned a value that decreases linearly with its Euclidean
distance from the grid center, clipped at zero outside the cone radius. The
radius is half the shorter dimension, with a minimum radius of one cell.

## Pseudo-code

```text
center = midpoint of grid
radius = max(1, min(width, height) / 2)
for each cell:
    distance = Euclidean distance from center
    value = 100 * max(0, 1 - distance / radius)
return raster
```

## Complexity

- Time: O(width × height).
- Memory: O(width × height) for the output raster.

## Edge cases

- Non-positive dimensions are rejected.
- A 1×1 grid contains the peak value 100.
- Values are finite and non-negative.

## GUI exposure

The current GUI has no synthetic-surface controls; a future sample-data menu
can offer “Cone”.
