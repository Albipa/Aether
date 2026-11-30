# Range Reclassification

## Purpose and signature

Maps numeric ranges to class values:
`MapAlgebra.reclassify(Raster source, List<RangeClass> ranges)`.

## Inputs, outputs, and parameters

Ranges must be ascending and non-overlapping. Each interval includes its lower
bound and excludes its upper bound; uncovered cells become NoData.

## Explanation and pseudo-code

```text
for each valid cell:
    find the range where minimum <= value < maximum
    output its class value, or NoData when no range matches
```

## Complexity and edge cases

Time O(n × ranges), memory O(n) for output. NoData propagates; invalid,
overlapping, or unordered ranges are rejected.

## GUI exposure

The future Reclassify dialog exposes an ordered table of value ranges and classes.
