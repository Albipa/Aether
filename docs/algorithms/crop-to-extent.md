# Crop Raster to Extent

## Purpose

Create a smaller raster containing source cells that overlap a requested world
coordinate rectangle.

## Inputs and outputs

- Input: a source `Raster` and finite `minX`, `minY`, `maxX`, `maxY` world
  coordinates.
- Output: a new raster snapped to source cell boundaries, clipped to the
  source footprint, with copied data and metadata.
- The source raster is unchanged.

## Parameters

- `minX`, `minY`: western and southern requested bounds.
- `maxX`, `maxY`: eastern and northern requested bounds.
- Bounds must describe a positive-area rectangle.

## Explanation

The requested rectangle is intersected with the source raster footprint. The
returned raster includes every source cell with positive-area overlap and
preserves source grid alignment. Requests that do not overlap the source or
contain no cells are rejected.

## Pseudo-code

```text
validate finite bounds and positive extent
intersect requested extent with source footprint
if intersection is empty: reject
convert intersection bounds to source row/column ranges
snap outward to whole source cells
copy the selected cells and update the lower-left origin
return output
```

## Complexity

- Time: O(number of copied cells).
- Memory: O(number of copied cells) for the returned raster.

## Edge cases

- Extents partially outside the source are clipped to the source.
- A bound exactly on a cell edge does not include cells beyond that edge.
- Zero-area, non-finite, non-overlapping, or cell-empty extents are rejected.
- Source NoData values are copied unchanged.
- The source raster is not modified.

## GUI exposure

The current GUI has no raster tools; a future crop action can accept a world
coordinate rectangle.
