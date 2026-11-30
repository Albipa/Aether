# Raster Image I/O

## Purpose

Import PNG/JPEG pictures as numeric rasters and export raster data as a
colormapped PNG.

## Inputs and outputs

- Import: an ImageIO-supported image and an optional channel; output is a
  single-band `Raster`.
- Export: a `Raster`, PNG path, and `ColorMap`; output pixels are packed ARGB.

## Parameters

Import channels are luminance, red, green, blue, and alpha. Luminance uses
Rec. 709 coefficients. Imported pixels use cell size 1 and origin (0, 0), as
ordinary images have no georeferencing. A colormap receives each valid value
and the raster's valid minimum and maximum.

## Explanation

Image import reads pixels from top to bottom and stores each selected channel
as a float. Image export passes each valid sample to the colormap. NoData
samples are exported with zero alpha, so they are transparent in the PNG.

## Pseudo-code

```text
decode image using ImageIO
for each pixel:
    extract requested channel or calculate luminance
    store as a raster sample
for PNG export:
    for each raster sample:
        write transparent pixel for NoData
        otherwise write the colormap's ARGB result
```

## Complexity

- Time: O(width × height).
- Memory: O(width × height) for the decoded image and raster during import, or
  the output image during export.

## Edge cases

- Unsupported or unrecognized inputs produce an `IOException`.
- Imported channel values range from 0 to 255.
- Luminance ignores alpha; the explicit alpha channel can be imported instead.
- PNG output retains the colormap's alpha channel and writes NoData transparent.
- Imported image grids use unit cells and are not georeferenced.

## GUI exposure

The current GUI has no image controls; a future import/export dialog can choose
an input channel or a display colormap.
