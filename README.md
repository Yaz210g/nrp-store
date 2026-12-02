# NRP Performance — iDrive App Store

NRP Performance–branded build of the open-source **mgu-store** app store for
BMW iDrive 7 / iDrive 8 (MGU) head units.

- Based on **mgu-store** by Robert Nisipeanu and IterioDev —
  https://github.com/robertnisipeanu/mgu-store
- License: **GPL-3.0-or-later** (see `LICENSE`). Third-party parts: `THIRD_PARTY_NOTICES.md`.
- Changes from upstream: see `apps/robertn_store/MODIFICATIONS.md`.

## What is different from upstream
- App display name shown on the head unit: **NRP Performance** (every language).
- Tile icon: the NRP Performance logo.
- No functional changes. The internal app id (`robertn_store`) is unchanged so
  installs and updates stay compatible.

The original project README is kept as `README-upstream.md`.

## Build
```
cd apps/robertn_store
node tools/build.js          # -> robertn_store@<version>.src.tgz
```

## Install on a head unit (already running mgu-deploy)
```
sh mgu-deploy.sh install --artifact /path/robertn_store@<version>.src.tgz
```
Then restart (cold boot). The tile shows **NRP Performance** with the NRP logo.

## License obligations (GPL-3.0)
This is a derivative work and stays under GPL-3.0-or-later. Keep `LICENSE`,
the upstream copyright, and `MODIFICATIONS.md` in the source. Anyone who
receives the installed software is entitled to this corresponding source.
