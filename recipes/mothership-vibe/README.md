# Recipe — Mothership Vibe (`climin-ai/mothership-vibe`)

Mothership Vibe is the first **multi-toolchain** app in this ecosystem: a Tauri 2
(Rust) shell that embeds a React SPA (pnpm workspace) and supervises two local
sidecars — a Go API server (`vibe-server`) and a Python FastAPI automation
service (`vibe-automation`, packaged with PyInstaller). It follows the same
locked release policy as every other Zvirox Linux app.

## Release outputs (locked policy)

Every `v*` tag produces **exactly three** x86_64 packages from one nfpm
manifest (`packaging/nfpm.yaml`), plus `SHA256SUMS` (and `SHA256SUMS.sig` when
`SIGNING_KEY` is set):

| Package | Install command |
| :--- | :--- |
| `mothership-vibe_<version>_amd64.deb` | `sudo apt install ./mothership-vibe_<version>_amd64.deb` |
| `mothership-vibe-<version>-1.x86_64.rpm` | `sudo dnf install ./mothership-vibe-<version>-1.x86_64.rpm` |
| `mothership-vibe-<version>-1-x86_64.pkg.tar.zst` | `sudo pacman -U ./mothership-vibe-<version>-1-x86_64.pkg.tar.zst` |

AppImage, Flatpak, Snap, plain `.tar.gz` and AUR/PKGBUILD are retired — the
Arch package is the prebuilt `.pkg.tar.zst` above (works on Arch, CachyOS,
Manjaro, EndeavourOS).

## Package layout

| Path in package | Source | Notes |
| :--- | :--- | :--- |
| `/usr/bin/mothership-vibe` | `apps/desktop/src-tauri/target/release/mothership-vibe` | Tauri shell; embeds `apps/desktop/dist` via `--features tauri/custom-protocol` |
| `/usr/bin/vibe-automation` | `target/release/vibe-automation` | PyInstaller one-file binary; the supervisor looks for it next to the app executable |
| `/usr/lib/mothership-vibe/vibe-server` | `target/release/vibe-server` | Static Go sidecar (`CGO_ENABLED=0`). Tauri resolves `/usr/lib/<productName>` (`/usr/lib/Mothership Vibe`); the supervisor's `resolve_resource_dir` prefers whichever directory actually holds `vibe-server`, so the package path `/usr/lib/mothership-vibe/vibe-server` is found |
| `/usr/share/applications/mothership-vibe.desktop` | `packaging/mothership-vibe.desktop` | `Exec=mothership-vibe`, `StartupWMClass=mothership-vibe` |
| `/usr/share/icons/hicolor/{32,64,128,256,512}x…/apps/mothership-vibe.png` | `packaging/icons/…` | Resized from `apps/desktop/src-tauri/icons/icon.png` |
| `/usr/share/doc/mothership-vibe/LICENSE` (deb/rpm) · `/usr/share/licenses/mothership-vibe/LICENSE` (arch) | `LICENSE` | MIT |

Runtime dependencies (nfpm overrides): `libwebkit2gtk-4.1-0`, `libgtk-3-0`,
`libayatana-appindicator3-1` (deb); `webkit2gtk4.1`, `gtk3`,
`libayatana-appindicator-gtk3` (rpm); `webkit2gtk-4.1`, `gtk3`,
`libayatana-appindicator` (archlinux).

## Files in this recipe

Copy into the app repository as-is (the app's `packaging/` directory mirrors this recipe byte-for-byte):

- `release.yml` → `.github/workflows/release.yml`
- `packaging/build.sh` → `packaging/build.sh` (local production build + nfpm packaging, wrapped by `pnpm build:packages`)
- `packaging/nfpm.yaml`
- `packaging/mothership-vibe.desktop`
- `packaging/scripts/postinstall.sh`, `packaging/scripts/preremove.sh`
- `packaging/icons/hicolor/*/apps/mothership-vibe.png`

## How the reusable workflow builds it

`release.yml` calls `zvirox/release-workflows/.github/workflows/linux-release.yml@v1`
in the default (single-binary) mode on `ubuntu-22.04`:

1. **validate-version** — tag `v<version>` must match `apps/web/package.json`,
   `apps/desktop/src-tauri/tauri.conf.json` and
   `apps/desktop/src-tauri/Cargo.toml` (`name = "mothership-vibe"`). Bump all
   three before tagging.
2. **Build frontend** — `pnpm install --frozen-lockfile && pnpm build` in
   `apps/web` with `pnpm_version: 12.29.0` (matches `packageManager` in the
   root `package.json`).
3. **extra_binaries_cmd** — builds the Go sidecar into `target/release/vibe-server`
   (with `go_version: 1.27.x` from `actions/setup-go`), installs `uv`, creates
   `apps/automation-py/.venv` (Python 3.12), installs `.[dev,build]` and runs
   `apps/automation-py/build.sh` (PyInstaller one-file; also stages
   `apps/desktop/src-tauri/binaries/vibe-automation-<triple>` for Tauri's
   `externalBin`), then copies the result to `target/release/vibe-automation`.
4. **build_cmd** — copies `apps/web/dist` into `apps/desktop/dist` (the
   `frontendDist` from `tauri.conf.json`) and runs
   `cargo build --release --locked --manifest-path apps/desktop/src-tauri/Cargo.toml --features tauri/custom-protocol`.
   The binary lands at `apps/desktop/src-tauri/target/release/mothership-vibe`.
5. **nfpm** — one manifest produces the `.deb`, `.rpm` and `.pkg.tar.zst`;
   `SHA256SUMS` (and `SHA256SUMS.sig` if signing secrets are set) is generated.
6. **Container smoke tests** — `ubuntu:22.04`, `ubuntu:24.04`, `fedora:latest`
   and `archlinux:latest` install the package, check the ELF binaries with
   `ldd` (no missing shared libraries), run `mothership-vibe --version`
   (`check_version_flag: true`), validate the desktop entry, and remove the
   package cleanly.
7. **publish-release** — GitHub Release with the three packages and checksums;
   pre-releases for `-`/`+` tags. `SHA256SUMS.sig` is created when the
   `SIGNING_KEY` / `SIGNING_KEY_ID` / `SIGNING_PASSPHRASE` repository secrets
   are set (signed with `Mothership Vibe Release <releases@climin.ai>`,
   fingerprint `B9E0C9B93230AC614E9A9598C19C63AD77209896`); otherwise signing is
   skipped with a log line. Because `climin-ai/mothership-vibe` is in a
   different organization from `zvirox/release-workflows`, the caller passes
   the three secrets **by name** — `secrets: inherit` only works within the
   same organization/enterprise and would silently deliver empty values.

## App-side prerequisites (PLAN.md P6.3 / P6.4)

- The repository uses the **SHA-256 git object format**; the reusable workflow
  checks out with `actions/checkout@v6` (v6.0.3+ initializes with
  `--object-format=sha256`).
- `apps/web/package.json`, `packages/shared/package.json`,
  `apps/desktop/package.json`, `apps/desktop/src-tauri/tauri.conf.json`,
  `apps/desktop/src-tauri/Cargo.toml` (and `Cargo.lock`) all carry the same
  version — the full tag version, including a prerelease suffix for `-rc`/`-beta`
  tags (e.g. `0.1.0-rc.1` for tag `v0.1.0-rc.1`; `0.1.0` for `v0.1.0`).
- `mothership-vibe --version` prints `mothership-vibe <version>` (headless).
- `apps/desktop/src-tauri/tauri.conf.json` keeps `frontendDist: "../dist"` (the
  build step copies the web SPA there) and `externalBin: ["binaries/vibe-automation"]`.
- The app resolves the sidecars in a packaged install: `vibe-server` from the
  Tauri resource dir (`/usr/lib/mothership-vibe/vibe-server`) and
  `vibe-automation` next to the executable (`/usr/bin/vibe-automation`).

## Manual local check (before tagging)

```bash
# from the app repo: builds SPA + Go + PyInstaller + Tauri release, checks
# version parity, then produces all three packages + SHA256SUMS in dist/packages/
VERSION=0.1.0 packaging/build.sh              # or: VERSION=0.1.0 pnpm build:packages
VERSION=0.1.0 packaging/build.sh --skip-build # re-package existing artifacts
desktop-file-validate packaging/mothership-vibe.desktop
```

Or call `nfpm` directly after building the three binaries:

```bash
VERSION=0.1.0 nfpm pkg --config packaging/nfpm.yaml --packager deb       --target /tmp/mothership-vibe_0.1.0_amd64.deb
VERSION=0.1.0 nfpm pkg --config packaging/nfpm.yaml --packager rpm       --target /tmp/mothership-vibe-0.1.0-1.x86_64.rpm
VERSION=0.1.0 nfpm pkg --config packaging/nfpm.yaml --packager archlinux --target /tmp/mothership-vibe-0.1.0-1-x86_64.pkg.tar.zst
```
