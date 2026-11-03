# How 3D reconstruction works: meshes, scans, photos and Gaussian splatting

[← Home](https://github.com/YukiUmetsu/kumiki-blender/wiki) · [Beginner Glossary](https://github.com/YukiUmetsu/kumiki-blender/wiki/Beginner-Glossary)

**The big idea:** A photograph shows *what an object looks like from one camera*. A 3D model must describe *what is there, including the parts the camera cannot see*. Different reconstruction methods solve different pieces of that puzzle.

You do not need any of these methods to build your [first tower](https://github.com/YukiUmetsu/kumiki-blender/wiki/Make-Your-First-3D-Model). This page is for understanding the advanced workflows, especially statues and historical objects.

## First: what is actually stored in a 3D object?

Imagine making a small statue out of paper triangles. Each triangle has three corner **vertices** (points). Connected triangles form a **mesh**, which describes the statue's actual 3D surface.

- **Geometry / mesh:** where the surface is, including the nose, fingers, folds and stone chips.
- **Texture:** an image laid over the surface, such as the color of weathered stone.
- **Material:** rules for how that surface reacts to light, such as whether it is shiny, dull or transparent.
- **Lighting:** the lamps or sunlight illuminating the object in a particular scene.
- **Camera:** the position and lens from which you see the result.

An excellent texture cannot fix a flat nose. A million triangles cannot fix a face with incorrect proportions. **Shape and appearance are different problems.**

## Four ways to build a 3D object

| Method | What you start with | What you obtain | Good for | Main limitation |
| --- | --- | --- | --- | --- |
| **Procedural modeling** | Code and measurements | An editable mesh | Repeated windows, columns, stairs, mechanical parts | The program does not automatically know the unique damage or anatomy of a real statue |
| **Sculpting / base-mesh fitting** | A starting mesh and visual references | A detailed mesh | Faces, cloth folds, hands, ornaments | Needs careful artist work and comparisons from many angles |
| **Photogrammetry** | Many *overlapping* photos of the same object | Camera estimates, a point cloud and often a mesh/texture | Real surfaces, monuments, scanned objects | Missing views, shiny surfaces and weak photo coverage produce holes or errors |
| **3D Gaussian splatting** | Many photos with estimated camera positions | A cloud of colored, soft 3D blobs optimized for rendering | Realistic views and camera moves through captured scenes | Not automatically a clean, editable, animation-ready mesh |

These methods can be combined. For a monument, you might use photogrammetry for measured shape, sculpt missing details, then apply physically based materials.

## Photogrammetry: making 3D from overlapping pictures

Think of walking around a statue with a camera. A small chip on the nose appears in several photographs, but in a slightly different place on each image. Software uses that change of viewpoint to estimate where the chip is in 3D.

### How it works, step by step

1. **Find matching features.** Software finds recognizable points (stone corners, cracks, carved details) shared by several images.
2. **Estimate the cameras.** It solves for each photo's camera position, angle and lens properties. This is **camera calibration / registration**.
3. **Build a sparse point cloud.** A first pass places a relatively small number of matched points in 3D. The common name for the combined camera-and-point process is **Structure from Motion (SfM)**.
4. **Estimate depth more densely.** Software compares many pixels between photos to guess the distance of visible surfaces. This is **Multi-View Stereo (MVS)**.
5. **Make a surface.** A **meshing** step joins the recovered points or depth information into connected polygons.
6. **Add photographs as textures.** It assigns 2D **UV coordinates** to mesh surfaces and places color into a **texture atlas** (a packed image containing different surface patches).
7. **Review and clean up.** Remove background fragments, fill or sculpt holes, correct scale and compare against reference images.

```mermaid
flowchart TD
    A["Overlapping photographs"] --> B["SfM: camera positions + sparse points"]
    B --> C["MVS: dense depth and points"]
    C --> D["Mesh: connected surfaces"]
    D --> E["UVs + photo textures"]
    E --> F["Review, clean up and export"]
```

**What are COLMAP and OpenMVS?** They are separate tools, not modeling styles. **COLMAP** can estimate cameras and sparse geometry; **OpenMVS** can use camera results to reconstruct denser surfaces, meshes and textures. Kumiki Blender has an [optional dense-photo workflow](https://github.com/YukiUmetsu/kumiki-blender/blob/main/docs/DENSE_STATUE_RECONSTRUCTION.md) that integrates these tools. It is more advanced than the beginner build commands and may require extra installations.

### Why photos sometimes fail

- Ten front photos do **not** replace one good side view: they reveal little about nose depth or the back of a head.
- Photos must **overlap**. The software needs to recognize the same surface features across images.
- Reflective metal, plain white walls and moving objects make feature matching harder.
- Background trees can accidentally turn into part of the reconstructed mesh. **Masks** tell the program which image pixels belong to the statue.
- [SAM 2 foreground segmentation](https://github.com/YukiUmetsu/kumiki-blender/wiki/SAM-2-Foreground-Segmentation) can create these masks from boxes and positive/negative clicks. Every mask still needs visual and cross-view QA before training.
- Shadows and sunlight may become stuck in the captured texture. See [de-lighting](https://github.com/YukiUmetsu/kumiki-blender/wiki/UV-Textures-and-PBR).
- The first reconstruction may have an **arbitrary scale**. Known measurements or **survey anchors** are needed to establish real dimensions.

**Important:** Photos from random websites are often taken with different cameras, at different times, and with little overlap. A large image count alone does not guarantee a workable reconstruction.

## Gaussian splatting: using soft 3D blobs instead of polygons

**Gaussian** describes a smooth mathematical shape, like a fuzzy ellipsoid. **Splatting** means projecting many of those shapes onto the screen to form the image.

Imagine recreating a statue using thousands or millions of tiny, partly transparent, colored clouds. Each cloud stores information such as:

- **Position:** where the cloud lives in 3D.
- **Size and rotation:** how wide it is and which way its ellipsoid points.
- **Color / view-dependent appearance:** what it contributes to the picture from different viewing directions.
- **Opacity (alpha):** how much it hides whatever is behind it.

### How it works, step by step

1. Take many overlapping photos around the subject.
2. Estimate where each camera was when the photo was taken, usually with an SfM tool.
3. Initialize 3D Gaussians, often from a sparse point cloud.
4. **Train / optimize** them: render an image from a known camera position, compare it with the real photo, and adjust the Gaussians to reduce the difference. Repeat many times. The method can add or remove Gaussians as it learns.
5. Render a new camera view by projecting the Gaussians onto the image, sorting visible contributions and blending their colors and transparency.

```mermaid
flowchart TD
    A["Photos + known cameras"] --> B["Initialize 3D Gaussians"]
    B --> C["Render a training view"]
    C --> D["Compare with real photo"]
    D --> E["Adjust blobs to reduce error"]
    E --> C
    E --> F["Render new views after training"]
```

This can give stunning visual results, especially for captured environments. But the result behaves more like a **renderable 3D photograph** than a sculptable statue.

### Gaussian splat versus ordinary mesh

| Question | Polygon mesh | Gaussian splat |
| --- | --- | --- |
| Can I select and move the statue's nose or fingers? | Usually yes, with suitable topology | Not directly; there is no conventional editable polygon surface |
| Can I apply new PBR stone materials and lighting? | Yes, when prepared correctly | Not in the same way; much appearance is already learned from the source photos |
| Can I render camera movement around captured scenery? | Yes | Often excellent within well-captured viewpoints |
| Can I export it as a normal GLB mesh? | Yes | Not simply; conversion to a mesh is a separate, potentially lossy process |
| What happens behind unseen areas? | Must be modeled, reconstructed or left missing | Unseen regions are also uncertain; novel views may show artifacts |

**A Gaussian splat is not the same thing as a dense point cloud.** A point cloud stores 3D sample locations, sometimes with color. A splat additionally has an optimized size, orientation and transparency so it can contribute smoothly to rendered images.

**NeRF (Neural Radiance Field)** is a related photo-based rendering approach. It learns a function that predicts color and density at positions in space. Both NeRF and Gaussian splatting try to reproduce camera views; the original 3D Gaussian method explicitly optimizes many blobs for efficient rendering, rather than using a conventional surface mesh.

Kumiki Blender's [main README](https://github.com/YukiUmetsu/kumiki-blender) documents the currently available commands. **Do not assume Gaussian splatting is a completed, built-in workflow simply because it is explained here.** Experimental pipelines may be developed on separate branches.

## Which method should I use for a statue?

| Your goal | Usually start with |
| --- | --- |
| Recognizable illustrative statue for a distant shot | Procedural model or a licensed existing mesh |
| Correct face, hands and clothing for close-up animation | Scanned or anatomical base mesh, multi-angle fitting and sculpting |
| Faithful reconstruction from many overlapping photos | SfM + MVS photogrammetry, then manual cleanup |
| Cinematic camera move through a real captured location | Consider Gaussian splatting, if your renderer supports it |
| A reusable model with swappable materials and reliable GLB export | Clean mesh with UVs and PBR materials |

No method guarantees perfect likeness. For a real monument, **compare neutral-lit front, side and three-quarter views before judging colors or dramatic lighting**.

## Learn the next pieces

- [SAM 2 foreground segmentation](https://github.com/YukiUmetsu/kumiki-blender/wiki/SAM-2-Foreground-Segmentation): how to preserve the whole statue and exclude background when reconstructing from photos.
- [UV, textures and PBR](https://github.com/YukiUmetsu/kumiki-blender/wiki/UV-Textures-and-PBR): how photos and material properties are attached to surfaces.
- [Mesh detail, LOD and export](https://github.com/YukiUmetsu/kumiki-blender/wiki/Mesh-Detail-LOD-and-Export): how to keep models detailed without making them unnecessarily heavy.
- [Use Reference Images](https://github.com/YukiUmetsu/kumiki-blender/wiki/Use-Reference-Images): a beginner-friendly quality workflow.

### Further reading (original sources)

- [3D Gaussian Splatting paper and project](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/).
- [COLMAP documentation](https://colmap.github.io/).
- [OpenMVS project](https://github.com/cdcseacave/openMVS).
