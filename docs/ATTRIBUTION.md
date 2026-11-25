# Attribution

better-smithay is a fork of Smithay. The overwhelming majority of the code is
upstream Smithay, under the MIT licence. Fork commits keep their original
authors through `cherry-pick -x` and are listed per feature in
`INTEGRATIONS.md`.

## Foundations

- **Smithay** — https://github.com/Smithay/smithay — Victor Berger, Victoria
  Brekenfeld and contributors. MIT. Wayland server infrastructure, DRM/KMS,
  renderers, input and protocol implementations.
- **niri** — https://github.com/niri-wm/niri — Ivan Molodetskikh (YaLTeR) and
  contributors. GPL-3.0-or-later. Not linked here, but the consumer whose
  requirements shape the fork.

## Fork lineages

| Project | Authors | Licence | Contributed |
| --- | --- | --- | --- |
| https://github.com/MEKCCK/smithay | MEKCCK and contributors | MIT | Stable `wp_color_management_v1`/representation, image descriptions, DRM connector colour state, GLES colour transforms, async flips/tearing, per-client seat filtering |
| https://github.com/losnoco/smithay | Christopher Snowhill (losnoco) and contributors | MIT | Vulkan renderer, DRM colour pipelines, SurfaceBarrier/delayed blockers, tone-mapping/luminance helpers, Nvidia guards, capture helpers |
| https://github.com/urayde/smithay | urayde and contributors | MIT | DRM async page-flip groundwork |

## Licence compatibility

| Component | Licence | Combine with better-niri (GPL-3.0-or-later) |
| --- | --- | --- |
| better-smithay / Smithay | MIT | Yes; keep the MIT notices |
| Wayland protocol XML | MIT / HPND-style as shipped | Yes; keep notices |
| Linux DRM headers | MIT / GPL-2.0 WITH Linux-syscall-note | Used as intended |

Obligations:

- Keep the upstream `LICENSE` and copyright headers; do not relicense
  Smithay-derived files.
- Preserve original authorship on ported commits (`cherry-pick -x` plus a note
  when the commit is adapted).
- Publish better-smithay under MIT.
