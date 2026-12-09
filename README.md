# sonic-libmlx
Molex SAI/OTAI and HAL libraries

Each directory contains debian packages needed to build SONiC sonic-ot-molex platform

## Branch ocs-544-hongruz (544 and QOCS144 vendor set: 544x544 and ocs-13ru platforms)

Build an image with `MOLEX_DEV_TYPE=ocs-544-hongruz`. The OCS320 set is the branch `ocs-320-hongruz`.
Not a release branch.

| deb | md5 | built from |
|---|---|---|
| `libhal-mlx-ocs-molex-1.1.0` | 765e89f6 | shasta `carmel-beta-sonic` 6cefc251: hal 15806633 (hal `dev` 90966d06 + halcli ocs-monitor exposures in microseconds), mgmt-lib 42220d1d, dsc-lib 6b7dbfc4, util-lib 16e2e780, util-lib-cpp aa1a6ca0, cfg fae6c759 |
| `libhalplatformclient-mlx-1.1.0` | 20f135fd | sonic-mlx-debs `platform/` of `ocs-544-hongruz` 93754ca |
| `libsai-ocs-mlx-1.1.0` | a0a259a9 | sonic-mlx-debs `sai/` of `ocs-544-hongruz` 93754ca (same `sai/` as `ocs-320-hongruz`), with liboplkocs of mgmt-lib 42220d1d |
| `allied-vision-1.0.5` | f6354a59 | shasta `debian/allied-vision` recipe aa937311; ships `/usr/local/lib/ocs-monitor/libocs_monitor_cv.so` 0.15.0 (md5 ffc9101d), which this liboplkocs needs |
| `libhal-mlx-model-1.1.0` | 765e89f6 | built with the set; byte-identical to the hal deb; not used by the ocs-molex image |

Built 2026-12-09. The 544 / QOCS144 set and the OCS320 set now share everything except hal: the monitor library
(mgmt-lib 42220d1d), the camera library (camera-lib b1aea3f, ocs-monitor-cv 0.15.0), the CLI and `sai/` are the same commits;
hal is on the `dev` line here and on the `platform` line for the OCS320.

Not yet tested on a QOCS144 or 544 unit. The previous set (3f19e64: shasta carmel-beta-sonic 33b85b88, ocs-monitor-cv 0.13.0,
allied-vision 1.0.4) is in this branch's history and on the branch `ocs-hongruz`.

The image recipe must ask for `allied-vision-1.0.5` (`platform/ocs-molex/allied-vision.mk`); the liboplkocs here does not load
with 1.0.4 or older. An image build also needs `INCLUDE_EXTERNAL_PATCHES=y` (the platform kernel config in
`platform/ocs-molex/non-upstream-patches`, e.g. `CONFIG_IGC=m`); its default is `n`. These debs are for the 544 and the
QOCS144 only: do not use them on an OCS-2RU or an OCS320.
