<p align="center">
  <img src="assets/logo.png" alt="Release Workflows logo" width="128" height="128" />
</p>

# release-workflows

Reusable GitHub Actions workflows for uniform Linux packaging and releases across the Starship Control and Linux desktop application ecosystem.

---

## Seven-Application Packaging & Release Audit Summary

Conducted on Nov 24, 2026 per the **Uniform Linux Release and Packaging Plan** (@Prakash); Mothership Vibe added Dec 20, 2026 (multi-toolchain recipe).

### Cross-App Comparison Matrix

| Repository | GitHub Repo Name | Cargo Bin Name | Tauri Product Name | Existing Workflows | Manifest Versions (Cargo / App / Tauri) | Latest Tag | Formats Currently Built | Rule 3 Conflicts / Discrepancies |
|---|---|---|---|---|---|---|---|---|
| **Starship Control** | `starship-control` | `starship-control` | `Starship Control` | `ci.yml`, `release.yml` | `0.1.0` / `0.1.0` / `0.1.0` | `v0.1.0-alpha.3` | `.deb`, `.rpm`, `.tar.gz` | None. Ready for nfpm. |
| **Agentic Tuneup Pro** | `agentic-tuneup-pro` | `agentic-tuneup-pro` (+ `atpd-helper`) | `Agentic Tuneup Pro` | **None** | `0.1.0` / `0.1.0` / `0.1.0` | `v0.0.4-alpha` | Previously manual `.deb`, `.rpm`, `.pkg.tar.zst`, `.tar.gz`, Flatpak, AUR | **No release workflow in git**; version manifest mismatch against tag `v0.0.4-alpha`. |
| **ScreenStudio Pro** | `screen-studio-pro` | `screen-studio-pro` | `ScreenStudio Pro` | `ci.yml`, `release.yml` | `0.0.1+alpha.9` / `0.0.1+alpha.9` / `0.0.1+alpha.9` | `v0.0.1-alpha.9` | `.deb`, `.rpm`, AppImage (143MB), Flatpak (264MB) | AppImage & Flatpak bloat to delete; Tauri productName produced dot-separated `ScreenStudio.Pro` package name. |
| **Audio Labs Pro** | `audio-labs-pro` | `alp-desktop` (+ `alp-cli`, `alp-infer`) | `Audio Labs Pro` | `ci.yml`, `release.yml` | `0.1.0` / `1.0.0` / `0.1.0` | `v0.0.1-alpha.9` | `.deb`, `.rpm`, Flatpak | **Binary name mismatch** (`alp-desktop` vs repo `audio-labs-pro`); Flatpak job to delete; version mismatch across manifests. |
| **Easy Edits Pro** | `easy-edits-pro` | `saturn-tauri` (+ `saturn-plugin-worker`) | `Easy Edits Pro` | `ci.yml`, `linux-packages.yml` | `0.1.0` / `0.1.0` / `0.1.0` | `v0.1.3-beta.2` | `.deb`, `.rpm`, Flatpak | **Binary name mismatch** (`saturn-tauri` vs repo `easy-edits-pro`); Flatpak to delete; version was dynamically mutated in CI. |
| **Net Watch Pro** | `net-watch-pro` | `netwatch-app` (+ `netwatchd`) | `Net Watch Pro` | `ci.yml`, `hardening.yml`, `release.yml` | `0.9.2-beta.4` / `0.9.2-beta.4` / `0.9.2-beta.4` | `v0.9.2-beta.4` | `.deb`, `.rpm`, `.tar.gz`, AUR source tarball | **Binary name mismatch** (`netwatch-app` vs repo `net-watch-pro`); AUR/tarball to delete; daemon & systemd unit to preserve. |
| **Mothership Vibe** | `climin-ai/mothership-vibe` | `mothership-vibe` (+ `vibe-server`, `vibe-automation`) | `Mothership Vibe` | `release.yml` (calls `linux-release.yml@v1`) | `0.1.0-rc.3` / `0.1.0-rc.3` / `0.1.0-rc.3` | `v0.1.0-rc.3` (signed pre-release) | `.deb`, `.rpm`, `.pkg.tar.zst` + `SHA256SUMS` + `SHA256SUMS.sig` | None. Multi-toolchain build (pnpm + Tauri/Rust + Go + Python/PyInstaller); repo uses the **SHA-256 git object format** (needs `actions/checkout@v6`+, which `linux-release.yml` now uses); caller is in a different org from this repo, so signing secrets are passed **by name** (not `inherit`); recipe at `recipes/mothership-vibe/`. |

---

## Rule 3 Conflict Analysis & Proposed Resolution Path

The packaging plan's **Rule 3** mandates:
> *Stop on conflicts. If an audit finds a name mismatch, an existing AUR or Flatpak name that differs from the repo name, versions that do not match the latest tag, or a repo with no release workflow at all, report it and wait. Otherwise continue.*

### 1. Binary Name vs. Repo Name Mismatches
* **Audio Labs Pro**: Repo is `audio-labs-pro`, but `crates/alp-desktop/Cargo.toml` sets `name = "alp-desktop"`.  
  * *Resolution:* Add `[[bin]] name = "audio-labs-pro" path = "src/main.rs"` in `crates/alp-desktop/Cargo.toml` so `cargo build --release` produces `/target/release/audio-labs-pro` natively without post-build bash renaming.
* **Easy Edits Pro**: Repo is `easy-edits-pro`, but `apps/saturn-tauri/Cargo.toml` sets `name = "saturn-tauri"`.  
  * *Resolution:* Add `[[bin]] name = "easy-edits-pro" path = "src/main.rs"` in `apps/saturn-tauri/Cargo.toml` so the output binary is `target/release/easy-edits-pro`.
* **Net Watch Pro**: Repo is `net-watch-pro`, but `app/src-tauri/Cargo.toml` sets `name = "netwatch-app"`.  
  * *Resolution:* Add `[[bin]] name = "net-watch-pro" path = "src/main.rs"` in `app/src-tauri/Cargo.toml`.

### 2. Discontinued Formats to Remove (AppImage, Flatpak, Plain Tarball, AUR)
* **ScreenStudio Pro**: Remove `flatpak` job from `.github/workflows/release.yml`, remove `args: --bundles deb,rpm,appimage`, and delete `packaging/flatpak/`.
* **Audio Labs Pro**: Remove `flatpak` job from `.github/workflows/release.yml` and delete `packaging/flatpak/`.
* **Easy Edits Pro**: Remove `install-proof-flatpak` job from `.github/workflows/linux-packages.yml` and delete `packaging/flatpak/`.
* **Agentic Tuneup Pro**: Delete `packaging/flatpak/`, `packaging/aur/`, and `packaging/appimage/`.
* **Net Watch Pro**: Remove AUR and plain tarball packaging steps from `.github/workflows/release.yml` and delete `packaging/arch/` (nfpm builds `.pkg.tar.zst` directly).

### 3. Version Alignment Across Manifests & Release Tags
* In ATP and ALP, workspace `Cargo.toml` had drifted (`0.1.0` vs tags `v0.0.4-alpha` and `v0.0.1-alpha.9`).
* *Resolution:* Enforce Section 5 of the plan — the git tag is the single source of truth. Synchronize manifests (`package.json`, `Cargo.toml`, `tauri.conf.json`) with the planned release version before tagging.

### 4. Repository with No Release Workflow
* **Agentic Tuneup Pro** previously had no `.github/workflows/release.yml`.
* *Resolution:* ATP implemented `nfpm` packaging and adopted this shared workflow alongside all six repositories.

---

## Locked Release Policy (Final & Enforced)

All Zvirox Linux desktop repositories (`starship-control`, `screen-studio-pro`, `audio-labs-pro`, `agentic-tuneup-pro`, `easy-edits-pro`, `net-watch-pro`, `mothership-vibe`) strictly follow this release manifest:

- **Locked Package Formats:** Every `v*` release produces **only** three native x86_64 packages built by `nfpm` from a single binary build (`packaging/nfpm.yaml`), plus `SHA256SUMS` (and `SHA256SUMS.sig` when `SIGNING_KEY` is provided):
  1. `<app>_<version>_amd64.deb`
  2. `<app>-<version>-1.x86_64.rpm`
  3. `<app>-<version>-1-x86_64.pkg.tar.zst`
- **Retired Formats:** AppImage, Flatpak, Snap, plain `.tar.gz` archives, and AUR packages/repositories are permanently removed from CI and future planning.
- **Verification Standard:** Package install, binary presence, desktop validation, and clean removal are verified automatically in clean CI containers (`ubuntu:22.04`, `ubuntu:24.04`, `fedora:latest`, `archlinux:latest`). Separate manual VM release-package tests are removed from planning requirements.
- **Manifest Version Parity:** CI enforces exact version parity between the git tag (`v<version>`) and `Cargo.toml`, `package.json`, and `tauri.conf.json`.

---

## Reusable workflow inputs (`.github/workflows/linux-release.yml`)

Callers pass `app_name`, `frontend_dir`, `package_manager`, `build_cmd`, `extra_binaries_cmd`, `binary_path`, `nfpm_config`, `runs_on`, `system_deps`, `per_distro_build` (+ `rpm_build_deps`/`arch_build_deps`), `smoke_*` and `check_version_flag` (see the workflow header for the full list). Two inputs cover non-Rust toolchains:

- `pnpm_version` (default `10`) — the pnpm version installed by `pnpm/action-setup` when `package_manager: pnpm`; set it to the app's `packageManager` (Mothership Vibe: `12.29.0`).
- `go_version` (default `""`) — when set, `actions/setup-go@v5` installs that Go toolchain in the build job(s) before `extra_binaries_cmd` (Mothership Vibe: `1.27.x`). Leave empty for apps without a Go sidecar.

`extra_binaries_cmd` is a single bash step, so it can install additional build tools itself (for example `uv` for a PyInstaller sidecar).

**Signing secrets & cross-organization callers:** the workflow reads `SIGNING_KEY`, `SIGNING_KEY_ID` and `SIGNING_PASSPHRASE` from `secrets`. Callers in a different organization from `zvirox/release-workflows` (for example `climin-ai/mothership-vibe`) must pass them **by name** (`secrets: { SIGNING_KEY: ${{ secrets.SIGNING_KEY }}, SIGNING_KEY_ID: …, SIGNING_PASSPHRASE: … }`); `secrets: inherit` only passes secrets to reusable workflows in the same organization or enterprise and silently yields empty values otherwise. When `SIGNING_KEY` is unset or empty the Sign Checksums step logs `No SIGNING_KEY provided; skipping GPG signing.` and no `SHA256SUMS.sig` is published.

**SHA-256 repositories:** the workflow checks out with `actions/checkout@v6`. v6.0.3+ detects the repository object format through the API and runs `git init --object-format=sha256`; older checkout lines initialize SHA-1 and fail with `couldn't find remote ref <sha>` on SHA-256 repos such as `climin-ai/mothership-vibe`. SHA-1 repositories are unaffected.

---

## Per-app recipes (`recipes/<app>/`)

Each recipe is the ready-to-copy release manifest for one app: the caller workflow (`.github/workflows/release.yml`), `packaging/nfpm.yaml`, the desktop entry, icons, package scripts and a README explaining the build inputs and package layout.

| Recipe | App | Build shape | Notes |
| :--- | :--- | :--- | :--- |
| [`recipes/mothership-vibe/`](recipes/mothership-vibe/README.md) | `climin-ai/mothership-vibe` | pnpm SPA + Tauri/Rust + Go sidecar + Python/PyInstaller sidecar | Multi-toolchain recipe; SHA-256 git repo (`actions/checkout@v6`); packages `/usr/bin/mothership-vibe`, `/usr/bin/vibe-automation`, `/usr/lib/mothership-vibe/vibe-server`, desktop entry, hicolor icons, LICENSE; `check_version_flag: true`; Mode A on `ubuntu-22.04`; includes `packaging/build.sh` (`pnpm build:packages`) for the identical local build |
