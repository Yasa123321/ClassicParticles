# Classic Particles — Android ARM64

Target:
- Geometry Dash Android 2.2091
- Geode v6.2.0
- Android ARM64-v8a

## Status (important)
This is a **buildable project scaffold / experimental v0.2.0**, not a verified
working Classic Particles release. The C++ side deliberately uses no undocumented
game hooks. The resource override approach is based on the public Player-Particles
project, which documents the original effect resource names:
`dragEffect`, `shipDragEffect`, `landEffect`, and `dashEffect`.

The authentic pre-2.2 particle plist data has not yet been verified. Do not call
the current package a faithful 2.1 recreation until those values and the in-game
rendering are checked against a trusted 2.1 resource dump.

## Build in the cloud
1. Create a new public or private GitHub repository.
2. Upload the contents of this folder to the repository root (not the ZIP itself).
3. Open the **Actions** tab.
4. Run **Build Android ARM64 Geode mod** (or push to `main`).
5. Open the completed workflow run and download artifact
   `ClassicParticles-Android64`.
6. Extract the artifact. It should contain a `.geode` file.
7. Install it with Geode on Android and test in a level.

## Local build
Requires Geode CLI, Android NDK, and Geode Android binaries:
```sh
geode sdk install-binaries -p android64
geode build -p android64
```

## Next engineering steps
1. Verify the actual Geode v6.2.0 SDK compatibility and CI result.
2. Obtain authentic 2.1-era `dragEffect.plist`, `shipDragEffect.plist`,
   `landEffect.plist`, and `dashEffect.plist` data.
3. Add the verified resources under `resources/geode/resources/` with their
   original filenames only after confirming Geode's resource search behavior.
4. Test all four effects in-game; add C++ hooks only if resource replacement
   proves insufficient.
