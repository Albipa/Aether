# Raster morph

## Purpose and signature

`RasterMorph.interpolate(from, to, progress[, easing])` creates a normalized
cell-wise transition between aligned rasters, such as a DEM and its slope.

## Inputs and outputs

- **Inputs:** two rasters with identical dimensions, cell size, and origin;
  progress in `[0, 1]`; optionally an easing curve.
- **Output:** a new raster whose valid samples are normalized to the shared
  minimum/maximum range of both inputs. Values are in `[0, 1]` for bounded
  easings and can overshoot for a spring easing.

## Parameters

- `progress`: normalized transition time.
- `easing`: defaults to smoothstep; may be any `Easing`.

## Explanation and pseudo-code

The shared range makes each input comparable on one scale. Both values are
normalized cell-by-cell, then linearly mixed using eased progress. The result
is normalized so it can also directly drive later 3D terrain height.

```text
commonMin = min(valid values in both rasters)
commonMax = max(valid values in both rasters)
p = easing(clamp(progress))
for each cell:
    if either input is NoData: output NoData
    else:
        a = normalize(from[cell], commonMin, commonMax)
        b = normalize(to[cell], commonMin, commonMax)
        output[cell] = a + (b - a) * p
```

## Complexity

Time is `O(W*H)`; output storage is `O(W*H)`.

## Edge cases

- A cell is NoData if either source cell is NoData.
- A constant shared range maps valid samples to `0.5`.
- If both rasters contain no valid values, the output is entirely NoData.
- Misaligned rasters and invalid progress are rejected.

## GUI exposure

The story timeline's morph transition blends the selected raster layers and
provides normalized values for later 3D-height animation.
