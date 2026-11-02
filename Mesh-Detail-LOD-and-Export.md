# Mesh detail, topology, LOD and export: making detailed 3D models practical

[← Home](https://github.com/YukiUmetsu/kumiki-blender/wiki) · [UV, textures and PBR](https://github.com/YukiUmetsu/kumiki-blender/wiki/UV-Textures-and-PBR)

You can make a model with ten million triangles and still have a bad-looking face. You can also make a convincing model with far fewer triangles if its shape, material and lighting are well chosen.

This page explains **where detail comes from**, **why heavy models slow down**, and **how a big detailed asset becomes usable in a rendered video or a web scene**.

## Polygons and topology: what does “high-poly” mean?

A **vertex** is a point in 3D space. An **edge** joins two vertices. A **face** covers a region between several vertices. Most export and rendering pipelines can represent faces as **triangles**.

**Topology** is the pattern in which those points, edges and faces connect. Think of it as the arrangement of patches sewn into a fabric.

- **High-poly:** many polygons; can represent fine carvings, wrinkles or stone chips directly in geometry.
- **Low-poly:** fewer polygons; faster to store, load and render, but may lose small shapes.
- **Clean topology:** polygons arranged purposefully so the surface deforms, shades and edits predictably.
- **Messy topology:** triangles or stretched shapes arranged in ways that make later sculpting, UV mapping, rigging or material baking difficult.

The right polygon count depends on **how close the camera gets**. A distant mountain does not need the same detail as a statue's eye filling the screen.

## Why triangle count alone is a poor quality score

Consider two heads:

1. **Head A:** 2 million triangles, but the eyes and chin are in the wrong places.
2. **Head B:** 200,000 carefully placed triangles, with accurate eye sockets, cheekbones and profile.

Head B can look much more faithful. Adding tiny noise to a wrong base shape does not make the anatomy correct.

For close-up realism, prioritize detail in roughly this order:

1. **Silhouette and proportion:** overall height, width, face and body shape.
2. **Medium-scale forms:** eyes, ears, nose, mouth, hands, folds and large carvings.
3. **Surface structure:** chips, seams, cracks, erosion and sculpted grooves.
4. **Texture and material:** stone color, roughness, tiny normal-map grain.
5. **Lighting and rendering:** test the material under multiple angles.

## What is retopology?

Photogrammetry and sculpting can produce a dense mesh with millions of irregular triangles. **Retopology** means building a new, more orderly mesh that follows the same shape.

You can picture tracing a clean, efficient road network over a very detailed terrain map. The landscape stays similar, but the underlying structure becomes easier to use.

### How it works

1. Keep the dense **source mesh** as your reference.
2. Create a new mesh over its major surfaces, with loops around important features (eyes, mouth, elbows).
3. Project or **shrinkwrap** the new mesh toward the dense reference so it keeps the shape.
4. **UV unwrap** the cleaner mesh so textures can be placed consistently.
5. **Bake** small details from the dense reference onto the cleaner mesh's normal and other maps.
6. Compare both models, especially their outlines and fine features.

Retopology may be partly automatic, but **automatic retopology cannot reliably infer every artistic feature or animation joint**. Faces and hands often need extra attention.

## What is decimation?

**Decimation** reduces the number of mesh faces by removing points and simplifying surfaces while trying to preserve overall shape.

It is like compressing a detailed drawing by taking out some line segments. The drawing becomes lighter, but too much compression can erase something important.

Decimation is useful for scans where you need a lighter copy quickly. It is **not the same as retopology**:

| | Decimation | Retopology |
| --- | --- | --- |
| Main operation | Reduce faces on existing mesh | Build a new, deliberately organized surface |
| Usually fast? | Often | Usually more work |
| Good for | Lighter static scans | Animation, sculpt refinement, clean UVs and reusable production assets |
| Main risk | Flattening fine details, breaking thin pieces | Time-consuming; poor tracing can change the shape |

A sculpture with delicate fingers, eyelashes, deep relief or feathers can lose those features during heavy decimation.

## What is LOD (Level of Detail)?

**LOD** means keeping different versions of an object for different viewing distances or performance needs.

Imagine a statue in a film:

- **LOD 0 / highest detail:** close-up of the face, with carved eyelashes and stone damage.
- **LOD 1 / medium detail:** full-body shot; fewer polygons because the tiny details are no longer individually visible.
- **LOD 2 / low detail:** statue small in the background; a much simpler silhouette is enough.

The labels are conventions, not universal standards. A renderer can choose a cheaper version when the camera is far away. This saves graphics memory and processing time. For an offline film, you might simply choose the highest detail needed for each shot rather than switching versions dynamically.

### How a production LOD workflow works

```mermaid
flowchart TD
    A["Detailed source mesh or scan"] --> B["Create medium / low-poly copies"]
    B --> C["UV unwrap and bake detail"]
    C --> D["Check each silhouette and material"]
    D --> E["Choose the right LOD for the shot"]
    E --> F["Render or export"]
```

For example, reducing a textured scan to **25% of its faces** may make it easier to view, but that alone does **not** guarantee 25% of the file size, the same visual quality or a whole automatic set of LODs. Textures can use substantial memory independently of triangle count.

In the current [dense statue reconstruction guide](https://github.com/YukiUmetsu/kumiki-blender/blob/main/docs/DENSE_STATUE_RECONSTRUCTION.md), `--texture-decimate 0.25` creates a reduced-face **textured candidate** while preserving high-resolution reconstruction outputs. It is a specific workflow option, not a universal automatic LOD system for every asset in the catalog.

## How detail can live in geometry *or* a map

| Detail | Best represented by | Why |
| --- | --- | --- |
| Statue's nose shape | Real geometry | Changes the side profile and silhouette |
| Deep gap between arm and torso | Real geometry | Affects shape, occlusion and actual shadows |
| Large carved robe fold | Usually geometry | Seen from multiple directions |
| Tiny stone grain | Normal or bump map | Mostly affects light, not the outer outline |
| Subtle discoloration | Base-color texture | Changes appearance, not shape |
| Fine roughness variation | Roughness map | Changes reflection response |
| Deep crack in a close-up | Geometry or supported displacement | Needs real depth to look convincing at grazing angles |

See [UV, textures and PBR](https://github.com/YukiUmetsu/kumiki-blender/wiki/UV-Textures-and-PBR) for the difference between normal maps and displacement.

## What are PLY, OBJ, BLEND, GLB and GLTF?

These formats hold different pieces of a 3D workflow:

| Format | What it is | Typical use |
| --- | --- | --- |
| `.ply` | A format often used for point clouds or polygon meshes; may store vertex colors | Scan and photogrammetry intermediates |
| `.obj` plus `.mtl` and image files | Polygon mesh, UVs and material references in separate files | Exchange between reconstruction and modeling programs |
| `.blend` | Blender's editable project, including scene settings and native data | Continue modeling, shading, lighting and rendering |
| `.glb` | A binary glTF package that can contain meshes, materials, textures, animation and scene data | Portable 3D asset for viewers and other apps |
| `.gltf` | Text-based glTF description, sometimes accompanied by separate buffers and textures | Interchange or debugging portable assets |

**GLB is not just a renamed BLEND file.** Some Blender shader nodes, modifiers or render-only features cannot be represented directly by the standard GLB material model. A model may need baking or conversion to travel reliably.

A textured OBJ may depend on external `.mtl` and image paths; moving only the OBJ can make the texture disappear. A GLB often keeps its supported textures together in one file.

**A Gaussian splat is not automatically any of the mesh formats above.** Exporting it as an editable surface requires reconstruction/conversion and quality checks. See [How 3D reconstruction works](https://github.com/YukiUmetsu/kumiki-blender/wiki/How-3D-Reconstruction-Works).

## What does rendering mean? Cycles versus Eevee

**Rendering** means turning a 3D scene into an image by calculating what each camera pixel should look like. The renderer considers the model, material, light and camera.

Blender has different render engines:

- **Cycles:** a path-tracing renderer. It simulates many paths of light to produce physically plausible reflections, shadows and indirect lighting; higher-quality results can cost more render time and may show **noise** until enough samples are collected.
- **Eevee:** a real-time-oriented renderer. It uses faster techniques for interactive or quick results, with different visual tradeoffs and feature support.

Neither engine makes an inaccurate head become anatomically correct. A beautiful render is useful, but always inspect the actual shape and exported asset too.

### Why does the GLB look different outside Blender?

The other viewer may use different lights, environment maps, exposure, tone mapping or features. Also, some Blender-only material nodes may not export to glTF. To diagnose a mismatch:

1. Check whether the exported GLB includes the expected **mesh, UVs and PBR textures**.
2. Compare lighting and environment reflections across viewers.
3. Look for missing normal maps or unsupported shader effects.
4. Re-import the GLB into Blender and compare it against the source project.

## A realistic statue production path

1. Gather front, side, three-quarter, back and detail references.
2. Obtain accurate base geometry through a scan, photogrammetry or a suitable sculpting base.
3. Fix the big silhouette, head proportions, clothing and joints first.
4. Retopologize or decimate **only as much as the target shot requires**.
5. Add UVs, PBR materials and baked surface details.
6. Export a versioned GLB and check it in the **actual target viewer or video renderer**.
7. Compare multi-angle renders and keep a record of what still looks wrong.

This is a craft process, not a button that guarantees a photo-perfect result. For Kumiki-specific commands, start with the [dense reconstruction guide](https://github.com/YukiUmetsu/kumiki-blender/blob/main/docs/DENSE_STATUE_RECONSTRUCTION.md) or the [project README](https://github.com/YukiUmetsu/kumiki-blender).

### Further reading (official sources)

- [Blender manual: Decimate modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/decimate.html).
- [Blender manual](https://docs.blender.org/manual/en/latest/).
- [Khronos glTF specification](https://github.com/KhronosGroup/glTF/blob/main/specification/2.0/Specification.adoc).
