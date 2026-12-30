Coverage (cumulus_coverage.res, 2D) → Where clouds exist and where sky gaps are. A bright pixel means "cloud allowed here", a black (0) pixel means "no cloud, pure blue sky". Changing coverage_amount scales this to go from scattered clouds to overcast.

Base noise (cumulus_base_noise.res, 3D) → The main 3D shape of each cloud. It sculpts puffs inside the areas allowed by coverage. It is also the only noise used to compute shadows inside clouds (cheaper to sample on light rays).

Detail noise (cumulus_detail_noise.res, 3D) → The small bumpy cauliflower edges. It carves bumps and wispy bites out of the base shape's borders so clouds don't have smooth blobby outlines. Used only on visible cloud surfaces, never for shadows.

Occupancy (cumulus_occupancy.res, 3D) → Speed map for skipping empty air. Not part of the visual look at all — it just marks which coarse voxels contain cloud material (1) vs completely empty air (0) so the ray can jump over empty voxels in one step.
