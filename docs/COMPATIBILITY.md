# better-smithay compatibility

## Current pin

| Field | Value |
| --- | --- |
| Upstream | `Smithay/smithay` `master` |
| Base revision | `a38bb709a0400759b6a4fab6129e0f1dd72808c3` (2026-11-19) |
| better-smithay `master` | identical to the base; no custom commits yet |
| Consumed by | better-niri `Cargo.toml`, both `smithay` and `smithay-drm-extras` |
| MSRV | Rust 1.88 |

Landed work is listed in [`INTEGRATIONS.md`](INTEGRATIONS.md).

## Crates and feature coupling

- `smithay` and `smithay-drm-extras` are built from the same commit. Updating one
  without the other is a bug.
- better-niri currently enables:
  `backend_drm`, `backend_egl`, `backend_gbm`, `backend_libinput`,
  `backend_session_libseat`, `backend_udev`, `backend_winit`, `desktop`,
  `renderer_gl`, `renderer_pixman`, `renderer_multi`, `use_system_lib`,
  `wayland_frontend`.
- Planned addition for the optional Vulkan renderer:
  `renderer_vulkan` (plus whatever backend feature the renderer requires).
  GLES builds must not enable it.
- `smithay-drm-extras` is currently untouched by all audited forks; keep it at
  upstream unless a DRM feature requires a change.

## Source lineage

| Feature area | Fork | Revision audited |
| --- | --- | --- |
| Colour/HDR/Vulkan/SurfaceBarrier | `losnoco/smithay` `spicy-master` | `dba9452b` (50 commits over `79bbed5e`) |
| Colour rebase + seat filter | `MEKCCK/smithay` | `66b0670` (16 commits over `8a270232`) |
| Async flip groundwork | `urayde/smithay` | `17fd83d` |
| HDR reference | `reverb256/smithay` `hdr-modern` | `09e5147` (audited, not chosen) |
| HDR/colour reference | `dividebysandwich/smithay` | audited via the niri lineage |

## Known compatibility constraints

1. **Surface cache / transaction API drift.** losnoco's colour code targets
   Smithay from 2026-09-22; upstream has since reworked surface cache access and
   delayed transactions. MEKCCK's `fb3300c2` is the reference adaptation.
2. **xdg-decoration v2** is upstream now; do not keep the fork commit that adds
   version 2.
3. **Vulkan renderer** depends on DRM/GBM allocation and sync code; it cannot be
   taken without the async-flip and fence changes it was built on.
4. **Nvidia DRM colour pipelines** are special-cased in the fork (`FMT` matrix,
   ILUT, floating-point framebuffers). Do not remove those guards during rebases;
   they prevent kernel/driver errors.
5. **Seat filtering** changes global advertisement per client. Verify with
   multi-seat clients and the agent seat before enabling by default.
6. **Tearing control** is a Wayland protocol plus async commit support; drivers
   without async flip support must fall back to blocking commits.

## Version policy

- Track upstream `master` rather than release tags, matching niri's practice of
  pinning a commit.
- A pin bump is a reviewed commit that updates better-smithay, the two `rev`
  lines in better-niri, `Cargo.lock`, and this document.
- Never depend on a branch name in better-niri; always use a full commit hash.
- Do not publish a better-smithay release while it contains unreviewed
  experimental features; niri pins commits, not versions.
