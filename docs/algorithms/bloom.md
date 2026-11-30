# Raster glow and bloom

## Purpose

Render valid raster cells as soft luminous points and add a blurred halo around
bright regions for the ethereal map presentation style.

## Inputs and outputs

- **Input:** a single-band `Raster`, a `Colormap`, optional display bounds and
  aligned hillshade.
- **Output:** an ARGB `BufferedImage`; source NoData cells are transparent before
  softening and bloom.

## Parameters

- **Brightness exponent:** shapes the normalized data-to-light response; larger
  values keep low values darker.
- **Point radius:** finite Gaussian support in pixels used to soften cell points.
- **Bloom threshold:** normalized brightness in `[0, 1]` above which bloom is
  generated.
- **Bloom intensity:** non-negative additive blending strength.
- **Bloom radius:** Gaussian support radius in pixels; zero disables bloom.
- **Streams-only threshold:** optional raw raster threshold; only cells strictly
  above it contribute light.
- **Animating:** renders at half raster resolution, averaging valid values
  (maximum value per block for streams-only mode).

## Explanation

Each valid sample is normalized to the selected display range, mapped through a
colormap, and assigned alpha from its data brightness. A separable Gaussian
filter softens these single-cell points. Pixels above the bloom threshold form a
second light image; it is blurred separately and added to the softened image
with premultiplied-alpha additive blending. The renderer caches results by
raster and style options. Call `clearCache()` or `invalidate(raster)` after
editing a raster in place.

## Pseudo-code

```text
for each output pixel:
    average valid source samples in its raster cell block
    if no valid samples: leave transparent
    value = maximum in block for streams-only, otherwise mean
    color = colormap(clamp((value - minimum) / (maximum - minimum)))
    if streams-only:
        brightness = clamp((value - threshold) / (maximum - threshold)) ^ brightnessExponent
        if value <= threshold: brightness = 0
    else:
        brightness = normalized value ^ brightnessExponent
    base[pixel] = color with alpha scaled by brightness and hillshade

softened = separableGaussian(base, pointRadius)
bright = thresholdAndScale(base, bloomThreshold)
bloom = separableGaussian(bright, bloomRadius)
output = additiveBlend(softened, bloom, bloomIntensity)
```

## Complexity

For `W` by `H` output pixels, the implementation uses `O(W*H)` memory and
`O(W*H*(pointRadius + bloomRadius))` time because both Gaussian filters are
separable.

## Edge cases

- NoData and non-finite source samples do not produce base light.
- A flat valid raster maps to the midpoint of the colormap range.
- An empty/all-NoData raster renders fully transparent.
- Gaussian sampling replicates the nearest edge pixel; halos may extend into
  transparent NoData locations next to valid cells.
- A bloom threshold of `1` or intensity of `0` contributes no bloom.
- Preview mode rounds odd raster dimensions up when halving resolution.

## GUI exposure

The presentation panel exposes the ethereal glow style with colormap, streams
threshold, bloom threshold, intensity, and radius controls.
