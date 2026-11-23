# better-smithay integration plan and provenance

better-smithay is the single Smithay fork used by better-niri. At audit time it
is exactly upstream Smithay `a38bb709` (the revision niri upstream pins), with no
custom commits. This document defines how feature work will be added and where it
comes from.

## 1. Ground rules

- Base: `Smithay/smithay` `master`.
- One fork, one pin. better-niri references a single commit for both `smithay`
  and `smithay-drm-extras`.
- Feature commits are grouped by capability, preserve original authorship and
  carry the source repository/commit in the message (`cherry-pick -x`).
- When upstream lands an equivalent, delete our commit and rebase the remainder.
- No mixing of unrelated forks' branches: port commits, not branch tips.
- Vulkan stays behind Smithay's `renderer_vulkan` feature; GLES must always build
  and work without it.
- Do not modify `smithay-drm-extras` unless a feature requires it. If it changes,
  both crates move together.

## 2. Planned commit groups

| Group | Contents | Source |
| --- | --- | --- |
| Colour management / HDR | `wp_color_management_v1` + `wp_color_representation_v1`, image descriptions (PQ/BT.2020, sRGB, gamma, extended-linear/scRGB, custom primaries, BT.2100), surface feedback, connector colour state, DRM colour pipelines (drm_colorop), GLES colour transforms | losnoco/smithay `c3b85c9e`, `29db5bce`, `db1c0719`, `fb41e9a4`, `650a3457`; MEKCCK `6a158afd`, `8cd0fe0c`, `1397aa4e`, `69f415cb`, `0fceee8b` |
| Async flips / tearing | DRM async page flip, per-plane async formats, pending/queued frame access, `wp_tearing_control_v1` server | losnoco `7a7cbfed`, `68ef76c1`, `9e4ef8ad`, `a98fe4e7`, `b0832b49`, `0147580a`, `dba9452b`; urayde/smithay `17fd83d`; MEKCCK `6df9a643` |
| SurfaceBarrier / transactions | delayed blockers, multi-surface barrier, atomic group application, release tracking | losnoco `f06a5999`, `0a12ae58`, `4a33ddb7`, `1e5b84d1`, `556930ca` |
| Vulkan renderer | Vulkan backend allocator integration, renderer, texture import, custom shader programs, sync/fence interop, multi-GPU, capture helpers | losnoco `02631cb5`, `560cb473`, `c44575be`, `33617bb7`, `81e55219`, `1666159d`, `3cd5389b`, `17ba7822`, `0a163213`, `451815b0`, `707edde8`, `a3e90fa5` |
| Colour fixes for newer upstream | surface-cache adaptation, floating-point framebuffer handling, Nvidia FMT/ILUT rules, CRTC gamma LUT encode | MEKCCK `fb3300c2`; losnoco `a6a4be6d`, `cee8872a`, `c5c2d494`, `064e3066` |
| Seat filtering | per-client seat global filter (agent seat) | MEKCCK `32e62b9d` |

Protocols already upstream in Smithay and **not** part of our fork work:
`fifo`, `drm_syncobj`, `commit_timing`, `content_type`, `pointer_warp`,
`image_copy_capture`, `background_effect`, `xdg_toplevel_tag`, `xdg_decoration`
v2.

## 3. Merge spike results (2026-11-23)

Performed on scratch branches in better-smithay; aborted afterwards, nothing was
committed.

| Merge | Upstream base | Conflicts |
| --- | --- | --- |
| `losnoco/spicy-master` `dba9452b` (50 commits) | `a38bb709` | 3 files: `CHANGELOG.md`, `anvil/src/udev.rs`, `src/wayland/shell/xdg/decoration.rs` |
| `MEKCCK/smithay` `66b0670` (16 commits) | `a38bb709` | 1 file: `anvil/src/udev.rs` |

Interpretation:

- File-level conflicts are small, but **compilation is the real test**: losnoco's
  colour code predates 84 upstream commits, including the surface-cache and
  transaction reworks. MEKCCK already adapted part of it (`fb3300c2`).
- `xdg-decoration` version 2 is now upstream; drop the losnoco commit that
  duplicates it.
- `anvil` is an example compositor, not used by niri; resolving it is trivial
  and should not block a Smithay pin.

Do not treat the low conflict count as a finished merge.

## 4. Rebase procedure when upstream moves

```sh
git fetch upstream master
git switch master
git merge upstream/master
# drop commits whose functionality is upstream
# fix API drift
cargo check --workspace --all-features
```

Then update better-niri's two `rev` lines and `Cargo.lock`, and run niri's
`cargo check --workspace` with the local patch command from niri's
`docs/COMPATIBILITY.md`.

## 5. Validation expectations

A Smithay feature is not done until:

- The exact revision is consumed by better-niri and the workspace builds.
- GLES-only builds still work.
- Vulkan builds work when the feature is enabled, or fail with a clear
  configuration error, never a runtime panic.
- DRM features have a driver fallback (async flip → blocking commit, colour
  pipeline → GLES composition).
- niri's headless visual tests still pass.
- The hardware matrix in better-niri's `docs/TESTING.md` is updated with real
  results.
