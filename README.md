# redroid-rootfs

Versioned **redroid 12 (Android) ARM64** root filesystem releases for
[Droigo](https://github.com/ViSH-App/Droigo).

Each release ships `redroid-rootfs.tar.gz` (a `nativefs-export` bundle that
preserves each file's guest mode/uid/gid/rdev in `user.nativefs.stat` xattrs)
plus a `.sha256`. Droigo's **Download Root** build phase fetches the tarball
pinned by `ROOTFS_TAG`/`ROOTFS_URL` (see `app/Configs/GuestARM64.xcconfig`) and
verifies the sha256, so the ~568 MB image stays out of the app repo. Mirrors the
[`alpine-rootfs`](https://github.com/ViSH-App/alpine-rootfs) pattern used by ViSH.

Regenerate a bundle with `tools/make-rootfs-bundle.sh` in the Droigo repo.
