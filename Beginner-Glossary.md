# Beginner glossary

[← Home](https://github.com/YukiUmetsu/kumiki-blender/wiki)

You do not need to memorize these words. Come back here whenever you see an unfamiliar term.

| Word | Meaning |
| --- | --- |
| **3D model** | A digital object with width, height and depth |
| **Mesh** | A surface made from connected points, edges and faces, like a flexible wire frame covered in panels |
| **Vertex / vertices** | One point / multiple points on a mesh |
| **Polygon / face** | A flat surface section between mesh points |
| **Material** | A description of how a surface looks, such as red paint, dull stone or metal |
| **Texture** | An image or data map used to add color, fine detail or surface variation |
| **PBR** | Physically Based Rendering: materials defined by properties such as base color, roughness and normal maps |
| **Albedo / base color** | A surface's underlying color, ideally without shadows or highlights from the original photograph |
| **Metallic** | PBR value describing how much the surface behaves like a metal instead of stone, wood or plastic |
| **Roughness** | PBR property controlling how sharp or spread-out reflections look; not the same as darkness |
| **Normal map** | An image that makes small bumps appear in lighting without adding corresponding physical geometry |
| **Displacement map** | Height information used to move a surface's geometry, when the render or modeling workflow supports it |
| **Bump map** | A cheap lighting illusion of tiny surface bumps; usually does not change geometry |
| **Ambient occlusion (AO)** | Approximate shading caused by surfaces blocking surrounding ambient light, especially in creases |
| **UV / UV mapping** | 2D coordinates telling a texture image where it belongs on the 3D surface |
| **UV unwrapping / island** | Flattening mesh patches onto an image / one flattened patch |
| **UV seam** | A cut between flattened UV patches, potentially visible if the texture does not match across it |
| **Texture atlas** | One image containing multiple surface patches, laid out according to UV coordinates |
| **Texel / texel density** | One texture pixel / how many image pixels cover a given amount of model surface |
| **UDIM** | A convention for spreading UVs and textures over multiple numbered image tiles, starting at 1001 |
| **De-lighting** | Removing captured sunlight, shadow or other illumination from a photo texture so new lights can shade it correctly |
| **Baking** | Recording complex geometry or shading detail into an image map for a simpler model |
| **Geometry** | The actual 3D shape and physical structure of a model |
| **Topology** | The arrangement of vertices, edges and faces that make up a mesh |
| **High-poly / low-poly** | A mesh with many polygons / a simplified mesh with fewer polygons |
| **Retopology** | Rebuilding a mesh with a cleaner or more practical arrangement of polygons |
| **Decimation** | Automatically reducing mesh faces, with a possible loss of detail |
| **LOD (Level of Detail)** | Different detailed or simplified versions of a model chosen for camera distance or performance |
| **Scene** | A collection of models, lights and cameras |
| **Camera** | The viewpoint from which a picture or animation is rendered |
| **Render** | The process of producing a 2D image from a 3D scene |
| **Viewport** | The interactive 3D area inside Blender where you move your view |
| **Blender** | Free application for making, editing, rendering and animating 3D scenes |
| **GLB** | Portable binary glTF model file; can include geometry, materials, textures and animation |
| **Blend file** | Blender's native editable project file (`.blend`) |
| **Recipe** | A JSON file describing model parameters such as dimensions and color |
| **Catalog** | The list of available model families and their build instructions |
| **Rig / rigging** | Movable controls or skeleton relationships that let parts animate |
| **Revision** | One immutable output version, such as `r01` or `r02` |
| **CLI** | Command-line interface: a tool you run by typing commands in Terminal or PowerShell |
| **Python** | Programming language used to validate recipes and generate models in this project |
| **JSON** | Simple text format for named settings, using `{}`, quotes, commas and values |
| **Provenance** | A record of where an asset came from and what rights or evidence support its use |
| **Photogrammetry** | Reconstructing 3D shape or camera positions from multiple overlapping photographs |
| **SfM (Structure from Motion)** | Estimating camera positions and initial 3D points by matching features across photographs |
| **MVS (Multi-View Stereo)** | Estimating denser depth/surface information from multiple registered photographs |
| **COLMAP / OpenMVS** | Tools commonly used for SfM and dense multi-view 3D reconstruction, respectively |
| **Camera registration** | Finding where a real camera was and how it was oriented when it took a photo |
| **Point cloud** | A collection of 3D sample points, often produced by scanning or photogrammetry |
| **Mask** | An image marking which pixels belong to the subject and which belong to the background |
| **Segmentation** | Separating pixels in an image into regions, such as a statue and its surroundings |
| **SAM 2 (Segment Anything Model 2)** | A promptable AI model that predicts object masks from boxes or clicks in images and videos; it does not construct 3D geometry |
| **Positive / negative point** | A click telling segmentation to include part of the object / exclude a background region |
| **3D Gaussian splatting** | Representing a captured 3D scene with many optimized colored, translucent blobs that render from different camera angles |
| **Gaussian** | A smooth mathematical bell-shaped distribution; in 3D splatting it describes a soft ellipsoid |
| **Opacity / alpha** | How transparent or opaque a pixel, material or Gaussian splat is |
| **NeRF** | Neural Radiance Field: a learned representation that predicts color and density inside a 3D scene |
| **Silhouette** | Outer outline of an object as seen from one viewpoint |
| **QA** | Quality assurance: checks, visual reviews and comparisons used to catch errors |

Want to understand **how** the technology works rather than just memorize definitions?

1. [How 3D Reconstruction Works](https://github.com/YukiUmetsu/kumiki-blender/wiki/How-3D-Reconstruction-Works): photogrammetry, point clouds, Gaussian splatting and meshes.
2. [SAM 2 Foreground Segmentation](https://github.com/YukiUmetsu/kumiki-blender/wiki/SAM-2-Foreground-Segmentation): how masks separate statues from backgrounds.
3. [UV, Textures and PBR](https://github.com/YukiUmetsu/kumiki-blender/wiki/UV-Textures-and-PBR): UV maps, UDIM, roughness, normal maps, de-lighting and baking.
4. [Mesh Detail, LOD and Export](https://github.com/YukiUmetsu/kumiki-blender/wiki/Mesh-Detail-LOD-and-Export): retopology, decimation, performance and file formats.

You can also go back to [Start Here](https://github.com/YukiUmetsu/kumiki-blender/wiki/Start-Here) and [Make Your First 3D Model](https://github.com/YukiUmetsu/kumiki-blender/wiki/Make-Your-First-3D-Model).
