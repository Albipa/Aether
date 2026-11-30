# Plan Curvature

## Purpose and signature

Computes curvature across steepest slope:
`TerrainOps.curvaturePlan(Raster elevation, BorderMode borderMode)`.

## Inputs, outputs, and parameters

Uses first and second central differences from a 3×3 stencil; the caller
selects border behavior.

## Explanation and pseudo-code

With `p=dz/dx`, `q=dz/dy`, `r=d²z/dx²`, `s=d²z/dxdy`,
`t=d²z/dy²`, output is
`(r*q² - 2*s*p*q + t*p²) / (p²+q²)^(3/2)`.

```text
for each valid 3x3 stencil:
    compute p, q, r, s, t
    if p*p + q*q is zero: output NoData
    else evaluate the plan-curvature expression
```

## Complexity and edge cases

Time O(n), scratch memory O(1). Curvature units are inverse horizontal units.
NoData propagates; zero-gradient direction is undefined and becomes NoData.

## GUI exposure

The future Terrain menu exposes “Plan curvature” and border behavior.
