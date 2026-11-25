# better-smithay compatibility

## Current pin

| Field | Value |
| --- | --- |
| Upstream base | `Smithay/smithay` `master` `a38bb709a0400759b6a4fab6129e0f1dd72808c3` |
| First parent | `MEKCCK/smithay` `66b06706369ac97bbac2ef7711f7e85dd0d5a4fb` |
| Second parent | `losnoco/smithay` `spicy-master` `dba9452b7a75896f69a12f961096e8d70c3b1020` |
| Build commit | `c76148907cf6dae4441aa7224ac518bc120e356a` |
| Consumed by | better-niri `integration/elite-base` |
| MSRV | Rust 1.95 (edition 2024) |

The pin is `c7614890` (`vulkan: raise MAX_CUSTOM_TEXTURES to 8 and size the
descriptor pool for it`); better-niri consumes this exact commit for both
crates. Documentation commits after it do not change the crate.

## Crates and feature coupling

- `smithay` and `smithay-drm-extras` come from the same commit.
- better-niri currently enables:
  `backend_drm`, `backend_egl`, `backend_gbm`, `backend_libinput`,
  `backend_session_libseat`, `backend_udev`, `backend_winit`, `desktop`,
  `renderer_gl`, `renderer_pixman`, `renderer_multi`, `use_system_lib`,
  `wayland_frontend`.
- Vulkan support lives behind Smithay's `renderer_vulkan` feature. GLES builds
  must not enable it; better-niri will expose a separate `vulkan` feature.
- `smithay-drm-extras` is unchanged from upstream in this integration; keep it
  at the same commit.

## Protocol/feature coverage

Included by this fork (not upstream at `a38bb709`):

- `wp_color_management_v1` / `wp_color_representation_v1`.
- DRM connector colour state (`Colorspace`, `HDR_OUTPUT_METADATA`, max bpc).
- DRM colour pipelines (`drm_colorop`) and direct-scan-out programming.
- `wp_tearing_control_v1` server and DRM async page flips.
- SurfaceBarrier / delayed blockers.
- Vulkan renderer (feature-gated).
- Per-client seat filtering.

Already upstream, not fork work: `fifo`, `drm_syncobj`, `commit_timing`,
`content_type`, `pointer_warp`, `image_copy_capture`, `background_effect`,
`xdg_toplevel_tag`, xdg-decoration v2.

## Known constraints

1. **Surface-cache / transaction drift.** losnoco's colour code targets Smithay
   from 2026-09-22. MEKCCK's `fb3300c2` adaptation is part of the first parent;
   re-check after every upstream merge.
2. **Nvidia guards.** Floating-point framebuffer and ILUT/FMT handling in the
   DRM colour code prevents driver errors; do not remove them during rebases.
3. **Vulkan coupling.** The renderer depends on the async/flip/fence work and
   the DRM/GBM allocator. It cannot be taken in isolation.
4. **Tearing fallback.** Drivers without async flip support must fall back to a
   blocking commit.
5. **Seat filtering** changes per-client global advertisement; validate with the
   agent seat and multi-seat clients.
6. **No committed path override.** Use the local `cargo --config` patch command
   from better-niri's `docs/COMPATIBILITY.md`; a committed path breaks clean
   checkouts and CI.

## Version policy

- Track upstream `master` by commit, matching niri.
- A pin bump updates better-smithay, both `rev` lines in better-niri,
  `Cargo.lock`, and better-niri's compatibility document in one reviewed commit.
- Never depend on a branch name in better-niri.
