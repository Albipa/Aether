# Gaussian Blur

## Purpose and signature

Applies a reusable separable Gaussian kernel:
`FocalOps.gaussianBlur(Raster source, double sigma, BorderMode borderMode)`.

## Inputs, outputs, and parameters

Sigma is positive and measured in cells. Kernel support is clipped at
`ceil(3 × sigma)` cells on each side. The caller chooses border behavior.

## Explanation and pseudo-code

```text
build normalized 1D Gaussian weights over [-ceil(3*sigma), +ceil(3*sigma)]
apply horizontal weighted pass
apply vertical weighted pass to the intermediate raster
if any required sample in either pass is NoData: output NoData
```

## Complexity and edge cases

Time O(n × sigma), temporary memory O(n + sigma). Constant valid surfaces
remain constant with edge replication. NoData propagates through both passes.

## GUI exposure

The future renderer invokes this operation for configurable bloom blur.
