# PhotoTo3DModel — Input Photo Lighting, Framing & Background Standards for Single-Image 3D Meshes

Single-image 3D reconstruction models infer hidden depth, side profiles, and back-facing geometry directly from visual cues in one 2D frame. Improving input photograph discipline delivers dramatically larger mesh-quality gains than tweaking downstream slicer or decimation settings.

## Input Capture Quality Matrix

| Capture Variable | Ideal Setup | Avoid |
| --- | --- | --- |
| Background Contrast | Clean solid matte backdrop contrasting the subject | Busy shelves, patterned carpets, or overlapping objects |
| Lighting Quality | Even, diffuse overcast or softbox illumination | Direct on-camera flash or harsh directional cast shadows |
| Camera Angle | Eye-level or gentle 15° three-quarter hero view | Extreme top-down birds-eye or severe wide-angle distortion |
| Subject Completeness | Full uncropped silhouette with 10–15% breathing margin | Cropped limbs, cut-off bases, or occluding hands |
| Surface Finish | Matte or satin textures with clear geometric edges | Pure chrome mirrors or transparent glass without matte spray |

## Why Specular Reflections Confuse Depth Estimators

Just as in classical multi-view [photogrammetry](https://en.wikipedia.org/wiki/Photogrammetry), bright mirror-like highlights and strong cast shadows fool neural [3D modeling](https://en.wikipedia.org/wiki/3D_modeling) priors into carving false dents or protruding bumps into the reconstructed mesh surface.

## Full Capture Checklist & Examples

Creators preparing figurines, product prototypes, or tabletop miniatures for cleaner STL/OBJ/GLB exports can review side-by-side do's and don'ts in the [PhotoTo3DModel photo capture guide for AI 3D models](https://phototo3dmodel.online/guides/best-photos-for-ai-3d-model).
