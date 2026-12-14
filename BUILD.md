# LumeGX Vista Community 3.0.4

Modified 2026-12-14. Standalone launcher workspace derived from gabztoo/LumeGX-RDNA1
v1.0.8-beta.2 (46b8b11101acf4144927a407ade528dba5e65c31), based on ka1qux/clancy-larp.
Changes include the Vista interface and assets, Spanish and Brazilian Portuguese
localization, language selection, public GitHub activity, GPU-aware filtering, stable and beta channels, release history, backups and recovery.
The workspace includes the launcher and its network helper. License GPL-3.0-or-later.
See LICENSE and the distribution notices.

Vista 3.0.4 adapts the launcher changes from gabztoo/LumeGX-RDNA1 PR #37
by devilchao0 (merge 8aa8a1483fbf2c02f957e26546ad4133610008c7).
The Game tab now has an opt-in skip-intro switch. Text fields support native
clipboard paste. Advanced also has an explicit paste button.
Vista adds per-release update buttons to the notification. Each action opens the existing confirmation step.

## Build for Windows x64

Install rustup, Visual Studio C++ Build Tools and the Windows SDK with rc.exe.
Open PowerShell in this directory. The toolchain file selects Rust 1.98.1.
Cargo downloads the dependencies pinned by Cargo.lock on the first build.

    $env:VISTA_RELEASE_REPO = "dgm21/LumeGX-Vista"
    $env:RUSTFLAGS = "--remap-path-prefix=$env:USERPROFILE=/rust --remap-path-prefix=$PWD=/build -C target-feature=+crt-static -C link-arg=/Brepro -C link-arg=/PDBALTPATH:%_PDB%"
    cargo build --locked --release --target x86_64-pc-windows-msvc -p larp-launcher
    cargo test --locked --release --target x86_64-pc-windows-msvc -p larp-launcher

Copy target\x86_64-pc-windows-msvc\release\larp-launcher.exe to the LumeGX
launcher folder as "LumeGX Vista.exe". Keep the original launcher.

## Optional publisher channel

The published build uses dgm21/LumeGX-Vista. The LumeGX engine channel always
uses the upstream project. A distributor can pin a separate public GitHub repository
they control when building Vista. Set the environment variable before compiling.

    $env:VISTA_RELEASE_REPO = "OWNER/REPOSITORY"

Set the Vista version in apps/larp-launcher/src/update.rs and apps/larp-launcher/build.rs.
For version 3.0.4, tag v3.0.4 and attach the complete
distribution ZIP with corresponding source, LumeGX-Vista-3.0.4.exe, and
LumeGX-Vista-3.0.4.exe.sha256. The checksum file must start with the hexadecimal
SHA-256 of that EXE. The updater checks the configured repository's stable releases
and replaces only the running Vista executable after confirmation. A checksum
checks integrity. Publication access must be protected by the distributor.
Existing builds without a pinned repository require one manual upgrade to opt in.

## Verification

The default tests use isolated temporary files. An optional integration test downloads
the upstream beta package into a new temporary directory and restores a synthetic
previous version without starting the game.

    cargo test --locked --release --target x86_64-pc-windows-msvc -p larp-launcher github_beta_update_and_restore -- --ignored




## Highlighting changes in a release

In apps/larp-launcher/src/highlights.rs, add a FEATURES entry for each new
or improved switch. Use its settings key and zero-based page, and record
the Vista release in which the change was made. Keep an existing revision
until that control changes again. Remove expired entries from the list.
The initial set covers the two changes introduced in 3.0.2.
For custom controls, reserve the badge area outside their hit targets and
call show_feature after painting the control. Check the three languages.
The launcher stores seen revisions locally in LumeVista.seen. Keep this
file out of distribution packages.