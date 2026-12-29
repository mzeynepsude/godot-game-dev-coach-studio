# Visual upgrade: from grey boxes to a finished look

Read this when a 3D scene works but looks plain: "make it realistic", "gerçekçi
yap", "oyunum çok basit duruyor", "film gibi olsun".

"Realistic" does not say what is missing. Find the missing step, fix that one,
look at the result, then go on.

## Before you start

1. **Is it fun yet?** If the mechanic is not proven with placeholders, say so and
   suggest that first. The user decides.
2. **Which look?** Read the style in the GDD, or ask. Realistic is one choice. A
   low-poly or stylized game usually skips step 4 and keeps step 5 simple.
3. **Which renderer and target device?** Check `project.godot` and see the table
   below. A web game always runs on Compatibility.
4. **Take a "before" picture** from a fixed camera in the running game. If you
   cannot take one, ask the user for a screenshot. Name the two or three steps
   that would change this scene most; do not recite all twelve.

## The steps, in order

Shape first, then material, light, air, and colour last.

| # | Step | Use it when | In Godot |
| :--- | :--- | :--- | :--- |
| 1 | Displacement | Water or ground is flat as paper | Vertex shader on a mesh with enough subdivisions. The material's **Height** setting is only a depth illusion |
| 2 | Real models | The silhouette does not say what the object is | Blender → `.glb`; call a modeling specialist ([tools-and-skills.md](./tools-and-skills.md)) |
| 3 | Instancing | The scene is empty | `MultiMeshInstance3D` with varied size and rotation. One MultiMesh is drawn whole or not at all, so split large areas |
| 4 | Normal map | Surfaces look like smooth plastic | `StandardMaterial3D` → Normal Map |
| 5 | PBR values | Cloth, stone and metal look alike | `StandardMaterial3D` → Albedo, Roughness, Metallic |
| 6 | Shadows | Objects seem to float | `DirectionalLight3D` → Shadow. Blurry: lower Max Distance |
| 7 | Ambient occlusion | Corners and contact points are too bright | `WorldEnvironment` → SSAO |
| 8 | HDRI sky | The sky is one flat colour | `WorldEnvironment` → Sky → `PanoramaSkyMaterial`. Turn the sun light to match the sun in the picture |
| 9 | Distance haze | Far hills are as sharp as near rocks | `WorldEnvironment` → Fog, with Aerial Perspective and Sun Scatter |
| 10 | Particles | Movement leaves no trace | `GPUParticles3D`, only where things touch |
| 11 | Bloom | Lamps and sun look dull | `WorldEnvironment` → Glow. Everything glows: raise HDR Threshold |
| 12 | Colour grading | All is in place but the colours do not belong together | `WorldEnvironment` → Adjustments |

## What makes a step look right

- **Displacement:** mix large and small waves; keep the mesh dense near the
  camera and coarse far away.
- **Instancing:** a few different base models, not one. Fill near, middle and far
  distance, and keep the player's path clear.
- **Normal map and PBR:** combine a coarse and a fine detail, and vary colour and
  roughness a little, so that no surface is perfectly even. Wet is shiny, cloth is matt.
- **Ambient occlusion:** only creases and contact points darken. If open surfaces
  look dirty, lower it.
- **Particles:** more with speed, and they fade out softly.
- **Colour grading:** slightly cool shadows and warm lights are a common start.
  Check that skin and the main character keep their colour.

## Renderer support (checked with the Godot 4.8 docs)

| Feature | Forward+ | Mobile | Compatibility |
| :--- | :--- | :--- | :--- |
| SSAO | Yes | No | Yes, simplified (since 4.6) |
| Fog | Yes | Yes | Yes |
| Volumetric Fog | Yes | No | No |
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

Do not use steps 11 and 12 to hide a weak model or an empty scene.

*Inspired by a 12-step video by [@cizirt](https://www.instagram.com/cizirt/) on
Instagram; rewritten for Godot.*
