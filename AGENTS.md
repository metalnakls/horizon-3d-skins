# 3D Skins

Read [README.md](README.md) for user settings and build instructions. The launcher compiles the crate and native mixins separately.

- `src/lib.rs` reads the saved distance through the client tick hook. `src/glue.rs` applies it to local and remote models before every frame, selects uncovered layers and resolves missing skin pixels.
- `src/cache.rs` shares models by skin, arm width and visible layers. `src/voxels.rs` builds the geometry. The arm mixin runs after the render event and falls through if the skin is unavailable.
- Use `cargo test --lib` with the matching SDK, then check all three mixins with the launcher's native build. Check slim and classic arms, armor, first person and the distance boundary in an approved client run.
