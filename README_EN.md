[Русский](README.md) · **English** · [← GPU gallery](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Code](https://github.com/Jigokuraku01/GPGPUTasks2026/tree/task09) · GLSL

# A waving character in GLSL

A small green character waves, looks around and blinks. I built the body and eye from signed distance fields in [one fragment shader](src/sdf_main.glsl). Moving a joint means changing the coordinates at which the shader evaluates a shape.

<p align="center">
  <a href="src/sdf_main.glsl"><img src="docs/images/sdf.webp" width="480" alt="A green one-eyed character waves on a red floor, moves its pupil and blinks"></a>
</p>

*4.2 seconds from the shader. Watch the eyelid close around 3.5 seconds.*

## How the character moves

- **Shape.** In [`sdBody`](src/sdf_main.glsl#L35-L72), I stretch spheres along the vertical axis to form the torso and arms. A [smooth union](src/sdf_main.glsl#L27-L33) blends the shoulders and feet into the body.
- **Wave.** I shift the sample point to the shoulder, rotate its coordinates in the XY plane, then evaluate the arm. The angle follows a cosine with pauses between groups of waves.
- **Gaze.** In [`sdEye`](src/sdf_main.glsl#L74-L110), the iris and pupil share one time-dependent offset. Their horizontal and vertical motions use different frequencies.
- **Blink.** A moving plane cuts across the eye once every four seconds. The skin color takes over above that plane.

The [ray marcher](src/sdf_main.glsl#L152-L172) uses the distance to the scene to advance each ray. The existing rendering code handles lighting, highlights and the shadow on the floor.

## Try it in a browser

Copy [`sdf_main.glsl`](src/sdf_main.glsl) into the **Image** tab of [Shadertoy](https://www.shadertoy.com/new) and press Play. The shader uses `iTime` and `iResolution` and needs no texture inputs.

To inspect the blink, try setting `phase` in `sdEye` to `3.5`. The lid stays closed while the arm keeps moving.

---

[← Ray tracing](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task08/README_EN.md) · [All projects](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/main/README_EN.md#projects) · [Rasterization →](https://github.com/Jigokuraku01/GPGPUTasks2026/blob/task10/README_EN.md)

[Original brief ↗](https://github.com/GPGPUCourse/GPGPUTasks2026/tree/task09)
