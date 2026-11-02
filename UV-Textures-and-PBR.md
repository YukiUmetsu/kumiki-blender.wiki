# UV, textures, PBR and UDIM: how a 3D surface gets its appearance

[← Home](https://github.com/YukiUmetsu/kumiki-blender/wiki) · [How 3D reconstruction works](https://github.com/YukiUmetsu/kumiki-blender/wiki/How-3D-Reconstruction-Works)

**Think of a 3D model as a plain white toy.** Its mesh gives it shape. Textures and materials explain whether it should look like chipped marble, rusting bronze, painted steel or polished glass.

This page goes one level deeper than the [beginner glossary](https://github.com/YukiUmetsu/kumiki-blender/wiki/Beginner-Glossary), with examples from statues and other realistic models.

## What are UVs? Why do we need them?

Imagine wrapping a gift in printed paper. You need to know which part of the picture should cover each part of the gift. **UV coordinates** do the same thing for a 3D mesh: they tell the renderer where each point on the model looks on a flat 2D image.

- **U** is the horizontal image coordinate.
- **V** is the vertical image coordinate.
- They are named U and V so they are not confused with the 3D directions X, Y and Z.
- A typical single texture occupies coordinates from **0 to 1** on each axis. For example, `(0.5, 0.5)` is near the middle of that tile.

**UV unwrapping** is the process of cutting a 3D surface into flat pieces that fit onto a 2D image. Blender calls each piece a **UV island**. The cuts between pieces are **UV seams**.

For a sculpture, one island might represent the front of a head and another its back. Seams are usually placed where they are less noticeable, but a visible color change at a seam can still look like a crack or sticker edge.

### How a texture actually reaches a polygon

1. Each mesh corner has a UV location such as `(0.2, 0.7)`.
2. When Blender renders that polygon, it works out the UV location for each visible pixel between the corners.
3. It samples a color or value from the texture image at that location.
4. The material uses the sampled value when calculating the final shaded pixel.

If a model has no useful UVs, a photographic texture may stretch, appear on the wrong area, or fail to map predictably. Some procedural shaders can use other coordinates, but portable image-textured GLBs usually rely on UV mappings.

## What is a texture atlas?

A **texture atlas** is one image containing many different surface pieces packed together, much like stickers arranged on a sheet. A photogrammetry tool might put the statue's face, robe and base into separate regions of the same atlas. Their UV islands point to those regions.

An atlas saves file and material overhead, but **how the pieces are packed matters**. A tiny face island receives fewer image pixels than a large base island, even when the face needs more visible detail.

**Texel** means *texture pixel*: a single pixel in an image used on the 3D surface. **Texel density** means how many texture pixels cover a given amount of real-world surface. For a close-up face, low texel density leads to blurry eyes and lips even if the mesh itself is detailed.

## What is UDIM?

**UDIM** is a way to use **multiple texture tiles for one model**, rather than squeezing everything into one square. Think of a picture book: each page holds a different part of the object at high resolution.

Instead of putting the entire statue on one image, you could have:

| Tile | Possible use |
| --- | --- |
| `1001` | Face and head |
| `1002` | Upper body and hands |
| `1003` | Robes and fine carving |
| `1004` | Base and damaged stone |

The tile numbers are a convention, not a quality setting. UV islands sit in numbered neighboring squares; image files often include the number in their filenames (for example, `stone_color.1001.exr`). A renderer that supports UDIMs uses the correct image for each square.

### Why use UDIMs?

- **More resolution:** Give facial carvings and fingertips more texture detail without making one enormous atlas.
- **Independent painting:** Work on each body region separately.
- **Cost:** More images consume storage, memory and setup time.
- **Compatibility:** Not all real-time renderers or GLB export pipelines support tiled UDIM images directly. A typical solution is to **bake/repack** the final look into compatible atlases before exporting.

**Kumiki Blender compatibility:** The [current material-pack guide](https://github.com/YukiUmetsu/kumiki-blender/blob/main/docs/MATERIAL_PACKS.md) explicitly lists native UDIM material-pack handling as **not yet supported**. You can learn and use UDIMs in Blender separately; do not expect the basic `--texture-packs` import to consume a UDIM set unchanged.

## What is PBR (Physically Based Rendering)?

PBR means **describing surfaces with properties inspired by real-world light behavior**. Instead of painting a bright white highlight directly onto a stone photo, you tell the renderer how rough the stone is. The renderer then computes the highlight from the actual lights and camera position.

That is why the *same* stone material can look different under cloudy daylight and a dramatic studio lamp while still behaving consistently.

A **PBR material** often uses several image maps. Each map answers a different question:

| Map / setting | Plain-English meaning | Statue example |
| --- | --- | --- |
| **Base color / albedo** | The underlying surface color, without an intentionally painted-in lamp or shadow | Gray limestone with subtle mineral variation |
| **Metallic** | How much the surface behaves like a metal | Bronze statue: near metallic; stone: nonmetal |
| **Roughness** | How broadly light scatters from tiny surface irregularities | Weathered stone: rough; polished bronze: smoother |
| **Normal map** | Which direction tiny patches *appear* to face when light hits them | Illusion of fine stone grain and shallow scratches |
| **Height / displacement** | How far the actual surface should rise or fall when geometry is displaced | Deep cracks, eroded carving and chipped edges |
| **Ambient occlusion (AO)** | Approximate darkness in tight creases where surrounding surfaces block ambient light | Subtle darkening between fingers or deep folds |
| **Opacity / alpha** | How see-through a surface is | Thin leaves, decals or transparent glass details |
| **Emissive** | Light-like color that the surface visibly emits | An illuminated sign or glowing control panel |

Not every object needs every map. A simple painted tower might only need base color, metallic and roughness. A close-up, aged stone face may need geometry detail plus higher-quality color, normal and roughness maps.

### Roughness is not darkness

Two stones can have the same gray base color but reflect light differently:

- **Low roughness:** reflection is concentrated into a clearer, sharper highlight.
- **High roughness:** reflected light spreads into a wider, softer highlight.

Roughness does **not** directly mean “dark color.” If a statue looks like shiny plastic, changing the roughness may help, but incorrect geometry or lighting can still be the real problem.

### Normal maps versus displacement

These are easy to confuse:

| | Normal map | Displacement |
| --- | --- | --- |
| Changes the actual silhouette? | **No** | **Can**, if supported and the geometry has enough resolution |
| Adds actual grooves to the mesh? | No | Yes, in a true geometric displacement workflow |
| Main advantage | Cheap surface-detail illusion | Real depth, depth shadows and close-up geometry |
| Main danger | Looks flat from a grazing angle | Can be expensive in memory and render time |

For example, a normal map may make the texture of stone look bumpy, but it cannot restore the missing height of a statue's nose. That needs geometry.

**Bump mapping** is another shading trick, often calculated directly from a height image without changing geometry. **Parallax mapping** can create a stronger depth illusion in some renderers but also does not create full editable geometry.

### Baking: turning expensive detail into a texture

Suppose you sculpt a very detailed stone head with millions of polygons. To use a smaller model in a video game or web scene, you can **bake** its fine surface direction into a normal map for a simpler mesh.

1. Keep the **high-poly** sculpture as your detailed reference.
2. Create a cleaner **low-poly** version with UVs.
3. Bake the difference in surface directions into a normal-map image.
4. Apply the baked image to the low-poly material.
5. Check the result from multiple angles: baked detail does not fix the low-poly outline.

You can also bake ambient occlusion or other maps. The kind of data, color-space handling and shader support matter; a bake is not guaranteed to survive every export format.

## Why scanned photo textures often look wrong in new lighting

A photo may contain **baked lighting**: sunlight, cast shadows, glare or a color tint from the environment. If you put that image into the base-color slot and shine a new studio light on it, the model can get **lit twice**. One set of shadows is baked into the photograph; another is produced by the renderer.

**De-lighting** tries to remove that original illumination so the image more closely represents the surface's own color.

How it generally works:

1. Identify parts that probably belong to the same real material, such as one kind of limestone.
2. Estimate lighting and shadow variation across the source photos or texture.
3. Remove or reduce those lighting effects while preserving genuine paint, mineral veins and weathering.
4. Use the corrected image as base color and let new scene lights create new shading.
5. Compare under several neutral light setups; look for strange bright patches or flattened details.

This is difficult: a dark patch might be an actual stain **or** just shadow. Automatic algorithms can mistake one for the other. You still need visual review and sometimes manual painting.

**Material separation** means dividing an object into physically different materials: for example, bronze skin, stone pedestal and painted lettering. Assigning one roughness value to everything can make the model look fake. **Roughness estimation** is the process of measuring or inferring how each region reflects light, ideally using multiple images or controlled lighting instead of guessing from one photo.

## How Kumiki Blender uses materials today

From the current main-branch [README](https://github.com/YukiUmetsu/kumiki-blender#reusable-pbr-surfaces) and [material-pack guide](https://github.com/YukiUmetsu/kumiki-blender/blob/main/docs/MATERIAL_PACKS.md):

- It can create repeatable procedural PBR **color, roughness and normal maps** for several materials.
- It can import **licensed base-color, roughness and OpenGL-style normal maps** through its supported material-pack workflow.
- It can preserve existing UVs or generate simple metric UV projections in supported workflows, and pack images into `.blend` and GLB exports.
- The basic material-pack importer is **not a general UDIM, true-displacement or full photo de-lighting solution**. Other finishing tools and experimental branches may exist; check their individual documentation.

If a finished Blender render looks different from a GLB in a web viewer, compare their **lights, environment reflections, material support and color management**. An exported GLB does not automatically carry Blender's entire studio lighting setup.

## A simple quality checklist

- [ ] Does the surface look believable under **neutral light**, not only dramatic light?
- [ ] Are UV seams hidden or color-matched?
- [ ] Are face and hand textures sharp enough for the intended camera distance?
- [ ] Are genuine crevices modeled in 3D rather than faked entirely with a normal map?
- [ ] Are photo shadows removed from base color where possible?
- [ ] Does the exported GLB still show the expected materials?

**Next:** [Mesh detail, LOD and export](https://github.com/YukiUmetsu/kumiki-blender/wiki/Mesh-Detail-LOD-and-Export).

### Further reading (official sources)

- [Blender manual: UVs and UDIM tiles](https://docs.blender.org/manual/en/latest/modeling/meshes/uv/workflows/udims.html).
- [Khronos glTF 2.0 specification: metallic-roughness PBR](https://github.com/KhronosGroup/glTF/blob/main/specification/2.0/Specification.adoc).
- [Kumiki material-pack details and limitations](https://github.com/YukiUmetsu/kumiki-blender/blob/main/docs/MATERIAL_PACKS.md).
