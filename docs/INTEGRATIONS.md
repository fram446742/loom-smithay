# better-smithay integration plan and provenance

better-smithay is the single Smithay fork used by better-niri. The current
integration branch makes **MEKCCK/smithay the first parent** and layers the
losnoco graphics work on top, so the colour-management implementation that
niri-elite already uses is preserved.

## 1. Current state

| Field | Value |
| --- | --- |
| Branch | `integration/elite-base` |
| Build commit | `c76148907cf6dae4441aa7224ac518bc120e356a` |
| First parent | `MEKCCK/smithay` `66b06706369ac97bbac2ef7711f7e85dd0d5a4fb` (`elite-color-management`) |
| Second parent | `losnoco/smithay` `spicy-master` `dba9452b7a75896f69a12f961096e8d70c3b1020` |
| Upstream base | `Smithay/smithay` `master` `a38bb709a0400759b6a4fab6129e0f1dd72808c3` |
| Consumed by | better-niri `integration/elite-base` (same commit for `smithay` and `smithay-drm-extras`) |

Verified:

- `cargo check -p smithay` with niri's GLES feature set: pass.
- `cargo check -p smithay --all-features` (Vulkan): pass.
- better-niri against this pin: `cargo test --workspace` 892 tests,
  `--no-default-features` 423, clippy without errors, fmt and packaging
  profiles: pass.
- Hardware: DP-1 on RADV passed Vulkan renderer selection, 10-bit scanout,
  explicit sync, VRR, two DRM devices and HDR signalling; other GPUs and the
  full client checklist remain unverified.

## 2. What each parent contributes

### MEKCCK/smithay (first parent, primary colour implementation)

- Stabilised `wp_color_management_v1` / `wp_color_representation_v1`.
- Image descriptions: PQ/BT.2020, sRGB, gamma, extended-linear/scRGB, custom
  primaries, Windows BT.2100, extended target volume.
- Surface feedback, stable identities and change notifications.
- DRM connector colour state in atomic commits.
- GLES renderer-level texture program override and solid-colour transforms.
- DRM async page flips and `wp_tearing_control_v1`.
- Per-client seat global filtering (needed by niri-elite's agent seat).

Key commits: `360134fb`, `8cd0fe0c`, `6a158afd`, `bd025ca0`, `0fceee8b`,
`69f415cb`, `1397aa4e`, `66b06706`, `e0993712`, `ce205532`, `7b5f3847`,
`6df9a643`, `32e62b9d`.

### losnoco/smithay (second parent, Vulkan and presentation)

- Vulkan renderer, texture import, custom fragment programs, multi-GPU backend,
  implicit-sync/fence interop, capture helpers and PQ/white-point handling.
- DRM colour pipelines (`drm_colorop`), per-plane pipeline discovery, programming
  for direct scan-out, CRTC gamma LUT encode offload, cursor-plane transforms.
- SurfaceBarrier/delayed blockers and transaction rework.
- Async flip request testing, pending/queued frame access, per-element scan-out
  denial, Nvidia colour guards.
- Tone-mapping/luminance helpers (`ImageDescription::max_luminance`).

Key commits: `29db5bce`, `c3b85c9e`, `a364187f`, `7e9cdda2`…`83e77290`,
`f06a5999`…`556930ca`, `9e4ef8ad`…`0147580a`, `db1c0719`, `fb41e9a4`,
`a6a4be6d`, `650a3457`, `560cb473`…`8665ae26`, `a3e90fa5`, `dba9452b`.

## 3. Merge resolutions

- `src/wayland/color/management/mod.rs`: the two versions were identical apart
  from `ImageDescription::max_luminance`, which is kept from losnoco.
- `src/wayland/tearing_control/mod.rs`: documentation-only difference; kept
  MEKCCK's text.
- `src/backend/drm/mod.rs`, `surface/mod.rs`, `renderer/element/mod.rs`: added
  losnoco's colour-pipeline module, imports and `ColorTransformUnsupported`
  variant.
- `src/backend/drm/surface/atomic.rs`: kept losnoco's async request test path and
  `color_pipeline: None` field.
- `src/backend/drm/compositor/mod.rs`: added losnoco's colour-pipeline helpers,
  post-blend draining, async presentation-mode handling and richer test-failure
  logging; MEKCCK's connector/HDR state remains.
- `anvil/udev.rs`: kept the async-aware vblank throttle.
- `xdg-decoration`: upstream's version 2 wins; the fork duplicate is dropped.

## 4. Rules

- One fork, one pin: better-niri always references a single commit for both
  `smithay` and `smithay-drm-extras`.
- Feature commits stay grouped and attributed (`cherry-pick -x`); when upstream
  lands an equivalent, drop our commit and rebase the remainder.
- Do not mix unrelated fork branches. Port commits, not branch tips.
- Vulkan remains behind Smithay's `renderer_vulkan` feature; GLES must always
  build without it.
- `smithay-drm-extras` moves together with `smithay` even when unchanged.
- No committed path override; local development uses the `cargo --config` patch
  documented in better-niri's `docs/COMPATIBILITY.md`.

## 5. Next steps

1. Port niri-spicy's niri-side Vulkan renderer and HDR/colour wiring onto the
   elite base, using this Smithay tree.
2. Add per-feature protocol tests and the hardware matrix from better-niri's
   `docs/TESTING.md`.
3. When upstream Smithay stabilises colour management, replace the private
   commits with the upstream versions and re-pin.
