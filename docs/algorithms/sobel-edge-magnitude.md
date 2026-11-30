# Sobel Edge Magnitude

## Purpose and signature

Computes local gradient magnitude:
`TerrainOps.sobelEdgeMagnitude(Raster source, BorderMode borderMode)`.

## Inputs, outputs, and parameters

Uses a 3×3 Sobel stencil normalized by `8 × cellSize`. The caller selects
NoData or edge-replicated borders.

## Explanation and pseudo-code

```text
for each cell with a complete valid 3x3 stencil:
    compute Sobel east and north gradients
    output sqrt(dx*dx + dy*dy)
```

## Complexity and edge cases

Time O(n), scratch memory O(1). NoData in the stencil propagates; flat cells
have magnitude zero.

## GUI exposure

The future Processing menu exposes “Sobel edge magnitude” and border behavior.
