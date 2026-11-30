# Rescale to Range

## Purpose and signature

Maps valid cells to a requested range:
`GlobalOps.rescale(Raster source, double outputMinimum, double outputMaximum)`.

## Inputs, outputs, and parameters

Output bounds must be finite and ordered. Source minimum and maximum define the
input range.

## Explanation and pseudo-code

```text
for each cell:
    preserve NoData
    if source is constant: output outputMinimum
    otherwise linearly map source range to output range
```

## Complexity and edge cases

Time O(n), output memory O(n). Empty input remains NoData; constants map to
the requested minimum.

## GUI exposure

The future Global Tools menu exposes numeric lower and upper output bounds.
