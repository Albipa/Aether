# Gaussian Ridge Surface

## Purpose

Generate a smooth ridge running across the raster's horizontal center.

## Inputs and outputs

- Inputs: positive width and height.
- Output: a unit-cell raster with a ridge peak of 100.

## Parameters

Width and height determine the grid. The ridge width is derived from height:
the Gaussian standard deviation is `max(1, height / 6)`.

## Explanation

Each row receives a Gaussian value based on its vertical distance from the
center row. All cells in the same row share that value, forming a horizontal
ridge.

## Pseudo-code

```text
centerRow = (height - 1) / 2
sigma = max(1, height / 6)
for each row:
    value = 100 * exp(-0.5 * ((row - centerRow) / sigma)^2)
    assign value to every cell in the row
return raster
```

## Complexity

- Time: O(width × height).
- Memory: O(width × height) for the output raster.

## Edge cases

- Non-positive dimensions are rejected.
- A one-row raster has a constant ridge value of 100.
- Values are finite and non-negative.

## GUI exposure

The current GUI has no synthetic-surface controls; a future sample-data menu
can offer “Ridge”.
