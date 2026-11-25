# Syncing better-smithay with Smithay upstream

The fork must stay mergeable: upstream is merged into the integration branch,
never force-rebased, and fork commits stay grouped per feature.

## Procedure

1. `git fetch https://github.com/Smithay/smithay.git master`.
2. Review new upstream commits touching the fork surface:
   - `src/wayland/color/`, `src/backend/drm/{color,colorop}.rs`;
   - `src/backend/drm/surface/`, `src/backend/drm/compositor/`;
   - `src/backend/renderer/{gles,vulkan,multigpu}/`;
   - `src/wayland/commit_timing/`, tearing control and seat handling.
3. Merge upstream `master` into `integration/elite-base` with a merge commit.
   Do not rebase published history.
4. Resolve conflicts in favour of upstream where it has an equivalent
   implementation; drop our commit and keep the remainder otherwise.
5. Build both configurations:
   - GLES: `cargo check -p smithay` with better-niri's feature set.
   - Vulkan: `cargo check -p smithay --all-features`.
6. Bump better-niri's `rev` for **both** `smithay` and `smithay-drm-extras` (they
   must match), then run the better-niri matrix (`docs/TESTING.md`).
7. Update `COMPATIBILITY.md` (pin), `INTEGRATIONS.md` (commits dropped/added)
   and better-niri's `docs/COMPATIBILITY.md`.

## Known conflict hotspots

| File / area | Why it conflicts |
| --- | --- |
| `CHANGELOG.md` | Both sides prepend entries; keep upstream's structure. |
| `anvil/src/udev.rs` | losnoco async-aware vblank throttle vs upstream edits. |
| `src/wayland/shell/xdg/decoration.rs` | Fork had a duplicate v2 implementation; upstream wins. |
| `src/wayland/color/management/mod.rs` | MEKCCK stabilisation plus losnoco `max_luminance`. |
| `src/backend/drm/compositor/mod.rs` | Colour pipelines, async presentation and logging interleave. |
| `src/backend/drm/surface/atomic.rs` | Async-flip request test path and `color_pipeline`. |
| `src/backend/renderer/element/mod.rs` | `ColorTransformUnsupported` variant. |

## Rules

- One fork, one pin. Never mix branches or ship two Smithays.
- Port commits, not branch tips. Keep `cherry-pick -x` attribution.
- If upstream lands a feature we carry, delete our copy rather than keeping a
  private duplicate.
- Vulkan stays behind `renderer_vulkan`; a GLES-only build must stay clean.
- Local development uses the `cargo --config` path patch documented in
  better-niri's `docs/COMPATIBILITY.md`; never commit a path override.
