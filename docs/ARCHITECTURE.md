# better-smithay architecture

better-smithay is a single fork of [Smithay](https://github.com/Smithay/smithay)
carrying the colour/HDR, presentation and Vulkan work needed by better-niri. It
is consumed by pinned commit, never by branch, for both `smithay` and
`smithay-drm-extras`.

## Lineage

- Upstream base: Smithay `master` `a38bb709`.
- First parent: `MEKCCK/smithay` `66b0670` (colour management, HDR connector
  state, GLES colour transforms, async flips/tearing, per-client seat filter).
- Second parent: `losnoco/smithay` `spicy-master` `dba9452b` (Vulkan renderer,
  DRM colour pipelines, SurfaceBarrier, tone-mapping, Nvidia guards).

Implementation details and per-feature commits live in `INTEGRATIONS.md`; the
pin and feature coupling live in `COMPATIBILITY.md`.

## Crate layout

- `smithay/` — the library. Forks add modules rather than restructure upstream
  directories:
  - `src/wayland/color/` — `wp_color_management_v1`/`wp_color_representation_v1`.
  - `src/backend/drm/color.rs`, `colorop.rs` — connector colour state and
    per-plane DRM colour pipelines.
  - `src/backend/drm/surface/` — atomic/legacy surface state, async flips.
  - `src/backend/renderer/vulkan/` — Vulkan renderer behind `renderer_vulkan`.
  - `src/backend/renderer/gles/` — GLES renderer, including the colour override,
    texture-cache cleanup and EGL tests.
  - `src/backend/renderer/multigpu/` — multi-GPU/multi-renderer, per-device
    caches (`cleanup_texture_cache`, `invalidate_caches`).
  - `src/wayland/commit_timing/`, `src/backend/drm/compositor/` — commit timing
    and SurfaceBarrier transactions.
- `smithay-drm-extras/` — scanners/helpers; unchanged from upstream but always
  pinned to the same commit.
- `anvil/` — upstream example compositor; kept compiling, not part of our
  integration surface.

## Feature boundaries

- `renderer_gl` and `renderer_multi` are always required by better-niri.
- `renderer_vulkan` is optional and maps to better-niri's `vulkan` feature.
  GLES-only builds must compile without it.
- `use_system_lib` is enabled by better-niri; no vendor fork of `wayland-rs`.
- `smithay-drm-extras` has no fork-specific feature; it moves with `smithay`.

## Integration boundary

better-niri depends only on the public Smithay API plus the fork's additive
modules. If a change can live in better-niri, it does not go here. Anything that
touches DRM atomic state, renderer internals or protocol dispatch stays in this
fork and is recorded in `docs/INTEGRATIONS.md`.
