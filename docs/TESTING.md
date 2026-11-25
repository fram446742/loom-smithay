# Testing better-smithay

## Build matrix

```sh
# GLES feature set used by better-niri
cargo check -p smithay

# Vulkan renderer
cargo check -p smithay --all-features

# Unit tests that do not need a DRM seat
cargo test -p smithay
```

The EGL renderer tests need a surfaceless EGL implementation. They run in CI on
Mesa; they skip or fail only when no EGL device is available. Tests that need
real DRM/KMS hardware are not part of the default suite.

## Integration checks (from better-niri)

Against the pinned commit:

```sh
cargo test --workspace                      # 892 tests at the current pin
cargo test -p niri --no-default-features    # 423 tests
cargo test -p niri --lib renderer_cleanup   # GPU cache cleanup, EGL
cargo clippy --workspace --all-targets
cargo fmt --all -- --check
packaging/scripts/verify.sh                 # every feature profile
```

## Hardware validation

Verified on DP-1 (AMD RADV, RX 9070 XT): Vulkan renderer, 10-bit scanout,
explicit sync, VRR, two DRM devices, runtime HDR auto/off/auto and HDR
signalling. Intel, Nvidia, multi-GPU scan-out and the subjective client
checklist (tearing in a game, commit-timing client, rotated transitions, mixed
HDR contrast, portal client) remain unverified.

Do not report a DRM feature as hardware-tested from a successful `cargo check`
alone. Record the GPU, driver, kernel and monitor with every hardware result.
