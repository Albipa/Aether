# ESRI ASCII Grid I/O

## Purpose

Read and write single-band raster data in the text interchange format used by
ArcGIS, QGIS, and the course exercises.

## Inputs and outputs

- Read: an `.asc` path; output is an `aether.core.Raster`.
- Write: a `Raster` and an output path; output is an ESRI ASCII Grid file.
- Read rows are interpreted north-to-south, with the lower-left origin stored
  separately from the top-first row order.

## Parameters

The six standard header fields are `ncols`, `nrows`, `cellsize`, one x-origin
(`xllcorner` or `xllcenter`), one y-origin (`yllcorner` or `yllcenter`), and
`NODATA_value`. Header keywords are case-insensitive.

## Explanation

The reader tokenizes from a buffered stream, validates the header, then reads
exactly `ncols × nrows` numeric samples into the raster's row-major array.
Center-origin coordinates are converted to lower-left corner coordinates by
subtracting half a cell. The writer emits the six conventional header lines,
full numeric precision, and rows in north-to-south order.

## Pseudo-code

```text
stream tokens from the file
read and validate six unique header fields
convert xllcenter/yllcenter to lower-left corner when needed
allocate raster from dimensions and geometry
read exactly width × height values into row-major storage
reject missing or trailing cell tokens
```

## Complexity

- Time: O(width × height).
- Memory: O(width × height) for the returned raster; file text is streamed and
  never loaded as one string.

## Edge cases

- Legacy lower-case headers and case variants are accepted.
- Duplicate, unknown, missing, non-finite, or invalid header values produce an
  `IOException` containing the path and line number.
- Truncated or extra cell data is rejected.
- Declared cell counts are checked against the file length and Java array limit
  before allocating raster storage.
- Individual tokens are bounded to 128 characters to reject malformed input
  without buffering an arbitrarily large token.
- NaN and infinite samples are read but written as the configured NoData value.
- The configured `NODATA_value` must be finite when writing.
- Output uses `xllcorner`, `yllcorner`, and `cellsize`, preserving fractional
  georeferencing instead of truncating coordinates.

## GUI exposure

The current GUI has no data-import controls; a future “Open Raster” action can
call `AsciiGridIO.readAsciiGrid` for `.asc` files.
