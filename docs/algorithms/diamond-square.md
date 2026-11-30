# Diamond-Square Terrain

## Purpose

Generate a reproducible, rough terrain surface without external data.

## Inputs and outputs

- Inputs: square size `2^n + 1`, initial roughness, and a random seed.
- Output: a square `Raster` with unit cells and lower-left origin (0, 0).

## Parameters

- `size`: at least 3; `size - 1` must be a power of two.
- `roughness`: finite, non-negative initial random displacement.
- `seed`: controls the deterministic random sequence.

## Explanation

The algorithm alternates square steps, which estimate each square center from
its corners, and diamond steps, which estimate edge/interior points from
available neighbors. A seeded displacement is added at each step; its
amplitude halves as the step length halves. Edges average only neighbors that
are inside the raster.

## Pseudo-code

```text
initialize four corners to zero
step = size - 1
displacement = roughness
while step > 1:
    half = step / 2
    set each square center to corner average + seeded displacement
    set each diamond point to available-neighbor average + displacement
    step = half
    displacement = displacement / 2
return raster
```

## Complexity

- Time: O(size²).
- Memory: O(size²) for the working values and output raster.

## Edge cases

- Invalid size or roughness is rejected.
- Roughness is bounded so generated float samples remain finite.
- Roughness zero yields a flat zero surface.
- The seed makes the same invocation reproducible.
- Generated values are finite and contain no NoData cells.

## GUI exposure

The current GUI has no data-generation controls; a future “Generate Terrain”
dialog can expose size, roughness, and seed.
