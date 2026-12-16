# LumeGX Vista Community 3.3.0

Modified 2026-12-16. Standalone launcher workspace derived from gabztoo/LumeGX-RDNA1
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
    $env:CARGO_TARGET_DIR = "$PWD\target"
    $env:RUSTFLAGS = "--remap-path-prefix=$env:USERPROFILE=/rust --remap-path-prefix=$PWD=/build --remap-path-prefix=$env:CARGO_TARGET_DIR=/target -C target-feature=+crt-static -C link-arg=/Brepro -C link-arg=/PDBALTPATH:%_PDB%"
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
For version 3.3.0, tag v3.3.0 and attach the complete
distribution ZIP with corresponding source, LumeGX-Vista-3.3.0.exe, and
LumeGX-Vista-3.3.0.exe.sha256. The checksum file must start with the hexadecimal
SHA-256 of that EXE. The updater checks the configured repository's stable releases
and replaces only the running Vista executable after confirmation. A checksum
checks integrity. Publication access must be protected by the distributor.
Existing builds without a pinned repository require one manual upgrade to opt in.

## Lab compatibility in 3.3.0

Vista accepts 1.0.7, 1.0.8 and numbered betas of 1.0.8 including Beta 3.
Other version lines require review. The Lab checks the layout, verifies the
active engine and shaders and compares its runtime DLLs against the port before
launch. Use --dry-run-lab to validate an existing trial without starting it.
The optional signed engine package remains on the v3.2.0 release.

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
## Optional Community Lab package

Vista ships separately from the experimental engine. The reviewed source revision is
https://github.com/SonicRaT/LumeGX-RDNA1/commit/2d0f5907cdf52a08c047a23086387227fb162093
and the Windows x64 build uses the 1.0.7 layout. The optional archive includes
the corresponding Source.zip, BUILD.txt and LICENSE. The installer extracts only
bin/larp.exe and its bin/shader-replace directory. It copies dependencies from the
existing port. No saves, mods or game files belong in either package.

The lab ZIP is optional and its digest is pinned to this build. Place the original
ZIP next to Vista or select it manually. To enable the in-app download, attach
Vista-Lab-SonicRaT-2d0f590.zip unchanged to v3.1.0 on the configured Vista channel.
The release feed and the list of forks cannot override the package URL or digest.
Test using VISTA_LAB_PACK set to the absolute archive path, then run

    cargo test --release --locked --target x86_64-pc-windows-msvc -p larp-launcher isolated_install_and_dry_run -- --ignored

## Signed SonicRaT engine channel

Use --page 8 to open the Lab directly. The original verified 2d0f590 package is
the initial install. After that, independent builds share the same trial profile
and mods directory. Each build has a separate shader cache. An atomic state file
selects the current and previous engines. Returning to the previous engine never
rolls back saves. News and branch commits are informational only.

The bundled manifest covers SonicRaT revision bdb4c1e8bd9f83b121325a6721d6c2f7ac799808.
Attach Vista-Lab-SonicRaT-bdb4c1e.zip unchanged to v3.2.0, or place the archive
beside the launcher. Publish the exact signed sonic-channel.json at the root of
the configured publisher's main branch after verifying the asset. Future packages
use increasing sequence numbers, a new full revision, and prerelease tags
lab-sonic-2, lab-sonic-3 and so on. Only reviewed builds with compatible runtime
paths should be signed. The signed payload contains schema 1, sequence, revision,
bytes, sha256, files, and notes in Spanish, Brazilian Portuguese and English.
Sign the UTF-8 payload with Ed25519. The launcher contains the public key only.
The optional integration test signed_upgrade_rollback_and_damage expects
VISTA_LAB_PACK and VISTA_LAB_UPDATE set to the absolute paths of the original
and bundled ZIP files.
## Manual progress transfer

With the game closed, Vista compares single-profile XGameSave data for title 7952987A
on both sides. A matching provider and committed manifests are required. The review
shows changed SARC slots and Player revisions. Conflicting revisions require care
because revision numbers alone cannot tell which story is further along.
The transfer keeps official-only slots and SettingsProfileSettings. The restore action
replaces the full saves directory. Both operations preserve the previous saves under
Vista-Lab\Backups. The trial is read-only during transfer. No automatic synchronization.
Run the progress and lab_interactions tests with the game closed.


## Chimera Lighting in Vista 3.3.0

Chimera is optional and installs into Vista-Lab/Chimera. The Lab checks the SHA-256
of Vista-Lab-Chimera-b2a13e8.zip and the embedded chimera.sha256 file list.
The official installation supplies the runtime DLLs. Local copies of official saves
and controls are made once. Copying mods requires a separate choice.
Use --dry-run-chimera to verify the installed trial without running the game.
Run the ignored chimera_clean_install test with VISTA_CHIMERA_PACK set to the absolute
path of the package. Without this variable the test checks the public download.
The engine archive includes its corresponding source and BUILD.txt.

Chimera Lighting by SLKops, based on SonicRaT rat-speed and icy's Chimera work.
https://github.com/SLKops/LumeGX-RDNA1/commit/b2a13e84f0653e7828e02a413cc22007d4329668
https://github.com/SonicRaT/LumeGX-RDNA1/commit/b7980ff4e8c1040301e5bcf54d7f2c9e1fcdeb35
