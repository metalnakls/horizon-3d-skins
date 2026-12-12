# 3D Skins

Read [README.md](README.md) for user settings and build instructions. The launcher compiles the crate and native mixins separately.

- `src/lib.rs` reads the saved distance through the client tick hook. `src/glue.rs` applies it to local and remote models before every frame, selects uncovered layers and resolves missing skin pixels.
- `src/cache.rs` shares models by skin, arm width and visible layers. `src/voxels.rs` builds the geometry. The arm mixin runs after the render event and falls through if the skin is unavailable.
- Use `cargo test --lib` with the matching SDK, then check all three mixins with the launcher's native build. Check slim and classic arms, armor, first person and the distance boundary in an approved client run.

## MCR pushes

W authorizes automatic fast-forward pushes after each commit and a sync
check at the end of each turn for this project, including all its mods.
This covers metalnakls-owned public and private repositories and forks.
Verify the outgoing commits and the live destination before pushing, then
verify the remote tip. Use the existing named branch on the owned remote.
If HEAD is detached, the destination is unclear, or earlier unpublished
work lacks approval, keep the commits local and report the blocker.
Never push to third-party upstreams or force-push. Branch creation, tags,
PRs, Pages deployments and releases require separate approval.
