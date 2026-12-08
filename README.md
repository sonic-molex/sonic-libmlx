# sonic-libmlx
Molex SAI/OTAI and HAL libraries

Each directory contains debian packages needed to build SONiC sonic-ot-molex platform

## Branch ocs-320-hongruz (OCS320 / OCS-8RU vendor debs, hal `platform` line)

For builds of sonic-buildimage-molex `ocs-hongruz` with `MOLEX_DEV_TYPE=ocs-320-hongruz ALLIEDVISION_VERSION=1.0.5` (OCS320,
platform `x86_64-ocs-molex_ocs-8ru-r0`, hwsku `OCS-8RU`). Branched from `ocs-320` (d0e6a77), which stays as it is. Not a
release branch.

All five debs are from sonic-mlx-debs `ocs-hongruz` d9ab7dd (2026-12-08; 7f5829b records the shasta commit) with shasta
`ocs-hongruz` fd01e087 at its pins:
hal dd49a8df (`platform` 414fda4d + the halcli ocs-monitor commands), mgmt-lib 42220d1d, cli c3359c0c, thirdparty fd0acb94 /
camera-lib b1aea3f6 (ocs-monitor-cv 0.15.0), debian aa937311, util-lib 16e2e780, util-lib-cpp aa1a6ca0, dsc-lib 6b7dbfc4,
cfg fae6c759; built with `sonic-mlx-debs-build.sh ocs-molex OCS-8RU all` against the SAI headers of sonic-buildimage-molex
ocs-hongruz.

| deb | what |
|---|---|
| `libhal-mlx-ocs-molex-1.1.0` | hal dd49a8df: OCS320 hal, `/etc/RegisterFile-OCS320.cfg`; halcli with the ocs-monitor commands (exposures in microseconds) |
| `libhalplatformclient-mlx-1.1.0` | sonic-mlx-debs `platform/` HalPlatformApi client, built with the same hal |
| `libhal-mlx-model-1.1.0` | byte-identical to `libhal-mlx-ocs-molex-1.1.0` (the OCS-8RU build packages the hal under both names); not used by the ocs-molex image |
| `libsai-ocs-mlx-1.1.0` | sonic-mlx-debs `sai/` d9ab7dd: as `ocs-320` (2539466) plus one fix - a correction-proposed alarm is cleared when the newest monitor round left the pair out (the 0.15.0 monitor records a quiet pair no more), where it was held for ever; bundles libhalapi from hal dd49a8df and liboplkocs mgmt-lib 42220d1d: ocs-monitor-cv 0.15.0 (the OCS320 K / A models with temperature), an OCS320 round runs at 100 us on both cameras until an exposure is set by hand, OCS320 proposal rule, four-axis correction, shared-shift check from the monitor PD connection table |
| `allied-vision-1.0.5` | shasta `debian/allied-vision` aa937311 with libocs_monitor_cv.so 0.15.0 (md5 ffc9101d), which this liboplkocs needs. 1.0.4 (0.13.0) is in this branch's history (cfe016f) |

A unit needs the 0.15.0 model tables under `<monitor dir>/mlp/` (k-linear-table.bin, kt-linear-table.bin, a-quad-table.bin;
at-linear-table.bin optional); the 0.13.0 K_linear.bin / A_quad.bin are refused.
The set before this one (be09082, libsai 2539466) ran on OCS320 #3 (192.168.0.77) on 2026-12-08; this one is built only. Do not use these debs on a 544 / QOCS144.
