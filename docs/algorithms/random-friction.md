# Random Friction Surface

## Purpose

Create reproducible movement-cost values for path and spatial-analysis
examples.

## Inputs and outputs

- Inputs: positive width and height and a random seed.
- Output: unit-cell raster with independent values in [1, 10).

## Parameters

The seed controls the deterministic random sequence. The output value range is
fixed to [1, 10).

## Explanation

Each cell receives an independent value from Java's seeded `Random`
generator. The same dimensions and seed reproduce the same surface.

## Pseudo-code

```text
initialize seeded random generator
for each cell:
    value = 1 + 9 * random()
return raster
```

## Complexity

- Time: O(width × height).
- Memory: O(width × height) for the output raster.

## Edge cases

- Non-positive dimensions are rejected.
- The lower bound is inclusive and the upper bound is exclusive.
- All generated cells are finite and valid.

## GUI exposure

The current GUI has no friction-generation controls; a future sample-data
dialog can expose dimensions and seed.
