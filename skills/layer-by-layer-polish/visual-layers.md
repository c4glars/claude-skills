# Visual layers for a real-time 3D scene

Work from top to bottom. Cost is a rough guide for a phone: low, mid, high. Measure your own scene; these are not measurements.

## 0. Base

Real models first (Poly Haven and Kenney offer CC0 assets; check the licence of each file). A box with 35 effects is still a box.

## 1. Surface: what is it made of?

| Technique | Gap it closes | Cost |
|---|---|---|
| Random tiling | the same patch repeats | low |
| Triplanar mapping | texture stretches on slopes | mid |
| Normal map | flat under light | low |
| Parallax depth | stones look printed | high |
| Texture blending | hard line between grass and path | low |
| Detail texture | blurry up close | low |
| Roughness map | everything shines the same | low |
| Metalness map | metal looks like plastic | low |

## 2. Light: do things stand in the same place?

| Technique | Gap it closes | Cost |
|---|---|---|
| Soft shadows | hard, cut-out shadows | mid |
| Contact shadows | objects float | low to mid |
| Ambient occlusion | corners as bright as walls | mid, low when baked |
| Bounce light | shadows are black | low with a hemisphere light or probe |
| Translucent leaves | trees are dark lumps | low |
| Light shafts | the sun has no presence | high |
| Leaf shadows | ground under a tree is empty | low with a cookie texture |

## 3. Links: water and wet ground

| Technique | Gap it closes | Cost |
|---|---|---|
| Planar reflection | water is a blue rectangle | high, draws the scene again |
| Screen-space reflection | wet ground reflects nothing | high |
| Refraction | nothing visible under water | mid |
| Depth colour | shallow and deep look alike | low |
| Caustics | the bed is dead | low with a scrolling texture |
| Shore foam | water and land do not touch | low |

## 4. Mood: is it one picture?

| Technique | Gap it closes | Cost |
|---|---|---|
| Fresnel rim light | the character melts into the background | low |
| Volumetric fog | no sense of distance | high; distance fog is low |
| Bloom | lamps do not glow | mid |
| Ground fog | the ground is bare | low with planes |
| Filmic tone mapping | bright areas burn out | low |
| Colour grading | colours do not belong together | low |
| Depth of field | the eye has no target | high |
| Anti-aliasing | edges crawl | low to mid |
| Chromatic aberration | rarely a real gap | low |
| Vignette | the eye leaves the frame | low |

Pick one time of day. Warm light with cool shadows carries a scene further than any single effect.

## 5. Motion: is it alive?

| Technique | Gap it closes | Cost |
|---|---|---|
| Wind | the world is frozen | low in the vertex shader |
| Surface traces | the character leaves no mark | low to mid |
| Particles | the air is empty | low to mid |
| Quality setting | weak devices stutter | saves cost |

## When to skip

- Stylised or low-poly art: skip most of layer 1. Light, colour and motion still work.
- Small screens with labels: skip depth of field and chromatic aberration, they blur text.
- Phones: try the cheap version first (distance fog, sky-colour fresnel instead of a mirror pass, baked occlusion).

## One technique per prompt

Name the technique, the target and a limit. Then capture and judge before the next one.

- "Add contact shadows under the buildings only. Keep the frame under 16 ms."
- "Add bloom to lamps and lit windows only. Nothing else may glow."
- "Add wind to grass and leaves in the vertex shader. Trunks stay still."

"Make it beautiful" gives no gap, no target and no limit, so nobody can tell whether it worked.
