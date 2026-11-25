# better-smithay feature inventory

Everything below is additive over Smithay upstream `a38bb709` unless marked
otherwise. Provenance commits are in `INTEGRATIONS.md`; the consumed pin is in
`COMPATIBILITY.md`.

| Feature | Where | Source | Status |
| --- | --- | --- | --- |
| `wp_color_management_v1` / `wp_color_representation_v1` | `src/wayland/color/` | MEKCCK | Integrated |
| Image descriptions: sRGB, gamma, PQ BT.2020, extended-linear/scRGB, BT.2100, custom primaries, target volume | `src/wayland/color/management/` | MEKCCK + losnoco `max_luminance` | Integrated |
| DRM connector colour state (`Colorspace`, `HDR_OUTPUT_METADATA`, max bpc) | `src/backend/drm/` | MEKCCK | Integrated |
| GLES texture-program override and solid-colour transforms | `src/backend/renderer/gles/` | MEKCCK | Integrated |
| DRM colour pipelines (`drm_colorop`) and direct-scan-out programming | `src/backend/drm/colorop.rs` | losnoco | Integrated |
| Async page flips + `wp_tearing_control_v1` | `src/backend/drm/surface/`, `src/wayland/tearing_control/` | MEKCCK/urayde | Integrated |
| SurfaceBarrier and delayed blockers | `src/backend/drm/compositor/` | losnoco | Integrated |
| Vulkan renderer (texture import, custom fragment programs, multi-GPU, capture helpers) | `src/backend/renderer/vulkan/` | losnoco | Integrated, `renderer_vulkan` feature |
| Per-client seat/global filtering | `src/wayland/` seat handling | MEKCCK | Integrated |
| Renderer texture-cache cleanup / cache invalidation on every device | `src/backend/renderer/multigpu/`, `gles/`, `vulkan/` | Smithay upstream | Upstream |

Already upstream at the base and not fork work: FIFO, DRM syncobj,
`commit_timing`, content type, pointer warp, image-copy capture, background
effect, xdg-toplevel-tag, xdg-decoration v2.

Deliberately not accepted: conflicting Vulkan/colour branches merged as tips,
GPU workarounds for a single vendor without a guard, and any second Smithay
copy. See the rules in `INTEGRATIONS.md`.
