# Easing and timeline playback

## Purpose and signature

Resolve ordered `Keyframe` values to a `Scene` at timeline time `t`, and play
that timeline through `PlaybackController`.

## Inputs and outputs

- **Inputs:** keyframes with layer names and opacity, a colormap, placeholder
  camera state, caption, positive duration, and easing-to-next.
- **Output:** a `Scene` with interpolated opacity, blended colormap, resolved
  caption/camera placeholder, and clamped time.
- **Playback output:** scene frames delivered to a listener on the Swing event
  dispatch thread.

## Parameters

- Timeline time and keyframe duration are in seconds.
- Available easings are smoothstep, ease-in-out cubic, ease-out cubic, and a
  damped spring with overshoot.
- Playback supports `play`, `pause`, `seek`, looping, and any positive finite
  speed multiplier.

## Explanation and pseudo-code

Each keyframe's duration is the transition interval to the next keyframe; the
last keyframe holds for its duration. The start keyframe's easing transforms
the normalized segment time. Layer opacity cross-fades over the union of active
layers, colormaps blend in linear-light color space, and discrete captions and
placeholder camera states switch at the eased midpoint. The timer ticks about
30 times per second, but advances from `System.nanoTime()` elapsed time rather
than counting ticks, avoiding accumulated timer drift.

```text
for each keyframe segment:
    if time is before this segment's end:
        u = clamp((time - segmentStart) / segmentDuration)
        p = segment.easing(u)
        opacity[layer] = lerp(startOpacity, endOpacity, clamp(p))
        colormap = blend(startMap, endMap, clamp(p))
        caption = startCaption if p < 0.5 else endCaption
        return scene
return final keyframe scene

on each Swing timer event:
    elapsed = (System.nanoTime() - lastTick) / 1e9
    position += elapsed * speed
    wrap if looping, otherwise stop at timeline duration
    deliver timeline.resolve(position) on the EDT
```

The spring curve has exact endpoints but can exceed 1 between them. Opacities
and colormap blend amounts are clamped, so spring overshoot does not create
invalid alpha values.

## Complexity

Resolving a scene is `O(K + L)`, where `K` is the number of keyframes scanned
and `L` is the number of active layers. Playback work per delivered frame is
the same; the timer aims for approximately 30 fps.

## Edge cases

- An empty timeline, invalid duration, non-finite seek time, or non-positive
  speed is rejected.
- Times outside the timeline are clamped to its endpoints.
- Exact keyframe boundaries resolve to the keyframe itself.
- Missing opacity entries mean opacity 1 for active layers and 0 for absent
  layers.
- Camera interpolation remains a placeholder until the camera model is defined.

## GUI exposure

The story editor exposes keyframe duration/easing and playback controls for
play, pause, seek, loop, and speed.
