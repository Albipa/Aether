# Focal Convolution

## Purpose and signature

Applies an odd-sized kernel: `FocalOps.convolve(Raster source, double[][] kernel, BorderMode borderMode)`.

## Inputs, outputs, and parameters

The kernel must be finite, rectangular, and odd-sized in both dimensions.
`BorderMode.NODATA` invalidates windows crossing the raster edge;
`EDGE_REPLICATE` repeats edge cells.

## Explanation and pseudo-code

The kernel is flipped in both axes (mathematical convolution). Any NoData
sample in the kernel footprint makes the output NoData.

```text
for each output cell:
    for each kernel position:
        sample the mirrored kernel offset using the selected border mode
        if any sample is NoData: output NoData
        otherwise accumulate sample * kernel weight
```

## Complexity and edge cases

Time O(width × height × kernel width × kernel height); output memory O(n).
Non-finite sums become NoData.

## GUI exposure

The future Focal Tools dialog exposes a custom odd-sized kernel and border mode.
