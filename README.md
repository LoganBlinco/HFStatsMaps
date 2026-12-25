# HFStatsMaps

Static north-up Holdfast map data. No hosting service, runtime dependencies or credentials are required. These renders were generated offline from a local build. Confirm distribution permission before publishing or sharing the imagery.

## Website integration

Once the repository has a remote, add it to the website with `git submodule add <repository-url> HFStatsMaps`. Clone consumers with `git clone --recurse-submodules` or run `git submodule update --init --recursive`. Pin the submodule commit in the website. The consuming developer can copy, bundle or serve just the required files. Exclude Git metadata from deployment.

1. Read `manifest.json` and require schemaVersion 1. Map keys are stable IDs. Match a replay name to the ID or aliases case-insensitively, ignoring spaces and punctuation.
2. Resolve the selected metadata path relative to the manifest. Resolve each image file relative to its metadata file. Only listed views are available:
   - `satellite` — overhead daylight render with terrain, structures, foliage and shadows.
   - `tactical` — cartographic tactical map with contours, hillshade, water/ice, translucent canopies and outlined cover footprints.
   - `thumbnail` — compact listing preview derived from `satellite`.
3. Use projection.bounds for the entire image. All views share this extent. The origin is at the top left in pixel space. Positive X goes right and positive Z goes up. Coordinates are metres. No rotation is needed.

```js
const { minX, maxX, minZ, maxZ } = metadata.projection.bounds;
const u = (player.x - minX) / (maxX - minX);
const v = (maxZ - player.z) / (maxZ - minZ);
const pixelX = u * imageWidth;
const pixelY = v * imageHeight;
```

Coordinates describe image edges. A fraction outside [0,1] indicates a point outside the image. Apply the same pan, scale and letterboxing to markers and image. Ignore player Y. Terrain bounds describe the main terrain. Null playableBounds means the gameplay boundary is unknown.

SHA-256 values cover the exact metadata or image bytes. Use the pinned commit to version the catalogue and the hashes to invalidate cached assets. Regenerate with MapData's export_maps.py. No raw game assets, replay data or player identifiers belong here.
