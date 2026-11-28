# aosp-rootfs

Versioned **source-built AOSP 17 (Android API 37) ARM64** root filesystem
releases for [Droigo](https://github.com/ViSH-App/Droigo).

Each `aosp17src-*` release is built from upstream AOSP 17 source via
`tools/aosp-source/` and `.github/workflows/aosp-rootfs.yml` in the Droigo
repository and publishes:

- `aosp-rootfs-kiosk.tar.gz` + `aosp-rootfs-kiosk.tar.gz.sha256` — the
  production kiosk guest image shipped in Droigo (`user.nativefs.stat` xattrs
  preserving guest mode/uid/gid/rdev, gfxstream + Ranchu HWC3/audio/sensors,
  native Codec2 hardware bridge, and `DroigoHome` / `DroigoIME`).
- `aosp-rootfs.tar.gz` + `aosp-rootfs.tar.gz.sha256` — the untrimmed companion
  guest rootfs from the same AOSP source build.

Droigo's **Download Root** build phase (`tools/fetch-rootfs.sh`) downloads the
release pinned by `ROOTFS_TAG` in `app/Configs/GuestARM64.xcconfig` and verifies
its SHA-256 digest before staging, keeping the multi-hundred-MB image out of the
application repository (matching [`alpine-rootfs`](https://github.com/ViSH-App/alpine-rootfs)
and [`ubuntu-rootfs`](https://github.com/ViSH-App/ubuntu-rootfs)).

Historical `v12.0.0-*` releases (`redroid-rootfs{,-kiosk}.tar.gz`) remain
immutable in the release archive for legacy regression gates in `vish-core`.
