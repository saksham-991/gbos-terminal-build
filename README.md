# gbos-terminal-build

Private build repo for com.gbOS.terminal self-contained artifacts:
- `build-proot.yml` — upstream proot v5.4.0 cross-compiled (arm64-v8a + x86_64), static, 16K-page-aligned binaries.
- `build-rootfs.yml` — Debian bookworm minbase rootfs tarballs (arm64 + amd64), GZIP packed.

No Termux-prebuilt binaries are used. Artifacts are downloaded and sha256-verified by the APK builder before bundling.
