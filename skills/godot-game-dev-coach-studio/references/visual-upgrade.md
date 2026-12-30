# Visual upgrade: from grey boxes to a finished look

Read this when a 3D scene works but looks plain: "make it realistic", "gerçekçi
yap", "oyunum çok basit duruyor", "film gibi olsun".

"Realistic" does not say what is missing. Find the missing step, fix that one,
look at the result, then go on.

## Before you start

1. **Is it fun yet?** If the mechanic is not proven with placeholders, say so and
   suggest that first. The user decides.
2. **Which look?** Read the style in the GDD, or ask. Realistic is one choice. A
   low-poly or stylized game usually skips step 5 and keeps step 6 simple.
3. **Which renderer and target device?** Check `project.godot` and see the table
   below. A web game always runs on Compatibility.
4. **Take a "before" picture** from a fixed camera in the running game. If you
   cannot take one, ask the user for a screenshot. Name the two or three steps
   that would change this scene most; do not recite all sixteen.

## The steps, in order

Shape first, then material, light, air, and colour last.

| # | Step | Use it when | In Godot |
| :--- | :--- | :--- | :--- |
| 1 | Displacement | Water or ground is flat as paper | Vertex shader on a mesh with enough subdivisions. The material's **Height** setting is only a depth illusion |
| 2 | Real models | The silhouette does not say what the object is | Blender → `.glb`; call a modeling specialist ([tools-and-skills.md](./tools-and-skills.md)) |
| 3 | Instancing | The scene is empty | `MultiMeshInstance3D` with varied size and rotation. One MultiMesh is drawn whole or not at all, so split large areas |
| 4 | Procedural texture | A road, wall or floor is one flat colour | `NoiseTexture2D` with Seamless on, as the albedo or roughness texture; or a shader |
| 5 | Normal map | Surfaces look like smooth plastic | `StandardMaterial3D` → Normal Map |
| 6 | PBR values | Cloth, stone and metal look alike | `StandardMaterial3D` → Albedo, Roughness, Metallic |
| 7 | Shadows | Objects seem to float | `DirectionalLight3D` → Shadow. Blurry: lower Max Distance |
| 8 | Ambient occlusion | Corners and contact points are too bright | `WorldEnvironment` → SSAO |
| 9 | HDRI sky | The sky is one flat colour | `WorldEnvironment` → Sky → `PanoramaSkyMaterial`. Turn the sun light to match the sun in the picture |
| 10 | Emissive | Windows, signs or crystals look dull at night | `StandardMaterial3D` → Emission. It does not light its surroundings without VoxelGI or SDFGI: add an `OmniLight3D` or `SpotLight3D` |
| 11 | Reflections | A wet or shiny floor looks matt | Low Roughness first, then `ReflectionProbe`; in Forward+ also `WorldEnvironment` → SSR |
| 12 | Distance haze | Far hills are as sharp as near rocks | `WorldEnvironment` → Fog, with Aerial Perspective and Sun Scatter |
| 13 | Volumetric fog | Lamp or window light leaves no trace in the air | `WorldEnvironment` → Volumetric Fog, Forward+ only |
| 14 | Particles | Movement leaves no trace | `GPUParticles3D`, only where things touch |
| 15 | Bloom | Lamps and sun look dull | `WorldEnvironment` → Glow. Everything glows: raise HDR Threshold |
| 16 | Colour grading | All is in place but the colours do not belong together | `WorldEnvironment` → Adjustments |

## What makes a step look right

- **Displacement:** mix large and small waves; keep the mesh dense near the
  camera and coarse far away.
- **Instancing:** a few different base models, not one. Fill near, middle and far
  distance, and keep the player's path clear.
- **Normal map and PBR:** combine a coarse and a fine detail, and vary colour and
  roughness a little, so that no surface is perfectly even. Wet is shiny, cloth is matt.
- **Ambient occlusion:** only creases and contact points darken. If open surfaces
  look dirty, lower it.
- **Emissive:** only real light sources glow. If everything glows, nothing stands out.
- **Reflections:** SSR shows only what is on the screen, so keep a `ReflectionProbe`
  for the rest. Puddles look better than a floor that is wet everywhere.
- **Volumetric fog:** keep it thin; the player must still see the way.
- **Particles:** more with speed, and they fade out softly.
- **Colour grading:** slightly cool shadows and warm lights are a common start.
  Check that skin and the main character keep their colour.

## Renderer support (checked with the Godot 4.8 docs)

| Feature | Forward+ | Mobile | Compatibility |
| :--- | :--- | :--- | :--- |
| SSAO | Yes | No | Yes, simplified (since 4.6) |
| Fog | Yes | Yes | Yes |
| Volumetric Fog | Yes | No | No |
| SSR | Yes | No | No |
| ReflectionProbe | Yes | Yes, up to 8 per mesh | Yes, up to 2 per mesh |
| Glow | Yes | Yes, looks different | Yes, fewer settings |
| Adjustments | Yes | Yes | Yes |

## After each step

- One step at a time, so that a problem has one possible cause.
- Take a picture from the **same camera** and compare it with the last one. No
  visible difference: adjust or undo the step.
- Measure the frame rate on the target device, or ask the user to. If it falls
  below the game's target, make the step lighter.
- Before you call it finished, the user watches the scene **moving** (`F5`):
  flicker, objects inside each other, things that float.

Do not use steps 15 and 16 to hide a weak model or an empty scene.

## Also exists, but not a step

Terms the user may meet in videos. Explain them when asked; do not suggest them
for every game.

| Term | What it does | In Godot 4.8 |
| :--- | :--- | :--- |
| Motion blur | Fast things smear, so speed is felt | We found no ready-made setting in the docs. It needs an add-on or a custom shader. Give the player an off switch: it makes some people feel sick |
| Spline animation | Something moves along a drawn curve: a fish shoal, a dragon, a camera | Ready-made: `Path3D` with a `PathFollow3D` child; animate its Progress |
| Speed ramping | A moment slows down, then speeds up | In the game: `Engine.time_scale`, kept above 0; sound does not slow with it. In a trailer: in the video editor |
| Rain | Falling drops set the mood | `GPUParticles3D` that follows the camera, with a wet floor from step 11 |

*Inspired by Instagram videos by [@cizirt](https://www.instagram.com/cizirt/),
[@dablabs.ai](https://www.instagram.com/dablabs.ai/) and
[@beco.cs1](https://www.instagram.com/beco.cs1/); rewritten for Godot.*
