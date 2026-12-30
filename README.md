### Cumulus Volumetric Cloud Shader

Raymarched volumetric cumulus rendered on a back-face-culled `BoxMesh` (`cull_front`), so the camera can fly freely in and out of the volume. Per pixel, an analytic ray–box intersection sets the march bounds `[t_start, t_end]`, clipped against the scene depth buffer for correct occlusion by terrain and geometry.

A conservative 3D **voxel occupancy grid** (`Texture3D`, point-filtered, repeating over the coverage tile and advected with wind) skips empty space: negative voxels advance the ray directly to the voxel exit wall without counting against the fine-step budget, while positive voxels switch to fine adaptive steps. Density is a pure function of position — coverage threshold remapping of tileable 3D Perlin/Worley base noise, modulated by a flat-bottom/coverage-dependent height profile and eroded at edges by high-frequency Worley detail noise. Because occupancy only controls step length and never cuts off density, voxel borders never produce visible seams.

Lighting runs a 6-step sun transmittance march (base noise only) combined with dual-lobe Henyey–Greenstein phase, powder darkening, analytic multiple-scattering octaves, height-graded ambient light, and distance haze, integrated front-to-back with premultiplied alpha. Main wind advects coverage while a secondary 3D shape wind and faster detail wind morph cloud billows in place at zero extra texture fetches.

### What the noises do:
Coverage (cumulus_coverage.res, 2D) → Where clouds exist and where sky gaps are. A bright pixel means "cloud allowed here", a black (0) pixel means "no cloud, pure blue sky". Changing coverage_amount scales this to go from scattered clouds to overcast.

Base noise (cumulus_base_noise.res, 3D) → The main 3D shape of each cloud. It sculpts puffs inside the areas allowed by coverage. It is also the only noise used to compute shadows inside clouds (cheaper to sample on light rays).

Detail noise (cumulus_detail_noise.res, 3D) → The small bumpy cauliflower edges. It carves bumps and wispy bites out of the base shape's borders so clouds don't have smooth blobby outlines. Used only on visible cloud surfaces, never for shadows.

Occupancy (cumulus_occupancy.res, 3D) → Speed map for skipping empty air. Not part of the visual look at all — it just marks which coarse voxels contain cloud material (1) vs completely empty air (0) so the ray can jump over empty voxels in one step.
