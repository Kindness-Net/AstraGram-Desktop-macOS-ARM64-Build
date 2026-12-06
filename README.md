# AstraGram macOS ARM64 builds

This repository hosts the dedicated Apple silicon (`arm64`) macOS build workflow and dependency cache for [AstraGram](https://github.com/Kindness-Net/AstraGram-Desktop), mirroring the Windows x64 / ARM64 split so each architecture gets a full 10 GB GitHub Actions cache quota.

## Cache & Dependency Architecture

- **Cold static dependencies (`Libraries` + `ThirdParty`)**: Stored as prerelease assets under `deps-macos-arm64-v5-*` (unlimited public GitHub Releases, zero 7-day expiry, zero bytes used from the 10 GB Actions Cache).
- **Hot incremental build caches (full 10 GB quota)**:
  - `macos-ccache-v2-arm64-*` (`CCACHE_MAXSIZE=7.5G`, pure app-only compilation cache via `Ninja Multi-Config`)
  - `macos-twidget-rust-arm64-v1-*` (prebuilt `libtwidget_helper_ffi.a`)
  - `macos-submodules-arm64-v1-*` (pre-packed shallow submodule trees)

## Activation for Production Releases

Before switching `Kindness-Net/AstraGram-Desktop/.github/workflows/build-release.yml` to dispatch `macos-arm64` here:

1. Add the repository secret `UPDATE_SIGNING_KEY` in **Settings -> Secrets and variables -> Actions**.
2. Ensure `REMOTE_BUILD_TOKEN` in `AstraGram-Desktop` has `actions:write` access to this repository.
3. Point `build-release.yml` and `.github/scripts/artifact_provenance.py` (`macos-arm64`) to `Kindness-Net/AstraGram-Desktop-macOS-ARM64-Build`, then narrow `AstraGram-Desktop-macOS-Build` to `x64`-only (`CCACHE_MAXSIZE: 7.5G`).

Standalone validation builds (`build_only=true`) work immediately without `UPDATE_SIGNING_KEY`.
