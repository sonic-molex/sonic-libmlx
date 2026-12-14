# sonic-libmlx
Molex SAI/OTAI and HAL libraries

Each directory contains debian packages needed to build SONiC sonic-ot-molex platform

## Branch ocs-544-hongruz (544 and QOCS144 vendor set: 544x544 and ocs-13ru platforms)

Build an image with `MOLEX_DEV_TYPE=ocs-544-hongruz`. The OCS320 set is the branch `ocs-320-hongruz`.
Not a release branch.

| deb | md5 | built from |
|---|---|---|
| `libhal-mlx-ocs-molex-1.1.0` | 290fba6f | shasta `carmel-beta-sonic` 3e286c58 with these submodule commits: hal b0bac6ed (hal `dev` 90966d06 + the halcli ocs-monitor and camera commands) plus the monitor table ids in `api_lib/inc/DevPdData.h` (the same header as hal `ocs-hongruz`; not committed on the hal `dev` line yet), mgmt-lib 701903a1, cli 19491cbf, dsc-lib 6b7dbfc4, util-lib 16e2e780, util-lib-cpp aa1a6ca0, cfg fae6c759 |
| `libhalplatformclient-mlx-1.1.0` | 0b3fc904 | sonic-mlx-debs `platform/` of `ocs-544-hongruz` 93754ca |
| `libsai-ocs-mlx-1.1.0` | 5c0385dc | sonic-mlx-debs `sai/` of 93754ca plus "sai: the correction queue records the check after each walk" (190214b, the same `sai/` as `ocs-320-hongruz`), with liboplkocs of mgmt-lib 701903a1 |
| `allied-vision-1.0.6` | 0cca8a0a | shasta `debian/allied-vision` recipe a7744c52, camera-lib 1ab84f20; ships `/usr/local/lib/ocs-monitor/libocs_monitor_cv.so` 0.16.0 (md5 02be2834, the same file as in the `ocs-320-hongruz` set), which this liboplkocs needs |
| `libhal-mlx-model-1.1.0` | 290fba6f | built with the set; byte-identical to the hal deb; not used by the ocs-molex image |

Built 2026-12-13, published 2026-12-14. The 544 / QOCS144 set and the OCS320 set share the monitor library (mgmt-lib 701903a1),
the camera library (ocs-monitor-cv 0.16.0), the CLI and `sai/`; hal is on the `dev` line here and on the `platform` line for
the OCS320.

Not yet tested on a QOCS144 or 544 unit: an image was built with this set (`ocs-dev-merge` 71d4e66fd) but has not run on
hardware. No single shasta commit pins this combination of submodules yet. The previous set (f3e9326: ocs-monitor-cv 0.15.0,
allied-vision 1.0.5) is in this branch's history.

The image recipe must ask for `allied-vision-1.0.6` (`platform/ocs-molex/allied-vision.mk`; the default on `ocs-dev-merge`);
the liboplkocs here does not load with 1.0.5 or older. An image build also needs `INCLUDE_EXTERNAL_PATCHES=y` (the platform
kernel config in `platform/ocs-molex/non-upstream-patches`, e.g. `CONFIG_IGC=m`); its default is `n`. These debs are for the 544 and the
QOCS144 only: do not use them on an OCS-2RU or an OCS320.
