# sonic-libmlx
Molex SAI/OTAI and HAL libraries

Each directory contains debian packages needed to build SONiC sonic-ot-molex platform

## Branch ocs-320-hongruz (OCS320 / OCS-8RU vendor debs, hal `platform` line)

For builds of sonic-buildimage-molex `ocs-hongruz` with `MOLEX_DEV_TYPE=ocs-320-hongruz` (OCS320, platform
`x86_64-ocs-molex_ocs-8ru-r0`, hwsku `OCS-8RU`). Branched from `ocs-320` (d0e6a77), which stays as it is. Not a release branch.

All five debs are from sonic-mlx-debs `ocs-hongruz` 2539466 (2026-12-08) with shasta `ocs-hongruz` 7463e7fe at its pins
(carmel-beta-sonic 02a67a05 + hal on the platform line): hal dd49a8df (`platform` 414fda4d + the halcli ocs-monitor commands),
mgmt-lib de19e2b4, cli c3359c0c, thirdparty c0abbdd4 / camera-lib fa153583, util-lib 16e2e780, util-lib-cpp aa1a6ca0,
dsc-lib 6b7dbfc4, cfg fae6c759, debian 50591494; built with `sonic-mlx-debs-build.sh ocs-molex OCS-8RU all` against the SAI
headers of sonic-buildimage-molex ocs-hongruz.

| deb | what |
|---|---|
| `libhal-mlx-ocs-molex-1.1.0` | hal dd49a8df: OCS320 hal, `/etc/RegisterFile-OCS320.cfg`; halcli with the ocs-monitor commands (exposures in microseconds) |
| `libhalplatformclient-mlx-1.1.0` | sonic-mlx-debs `platform/` HalPlatformApi client, built with the same hal |
| `libhal-mlx-model-1.1.0` | byte-identical to `libhal-mlx-ocs-molex-1.1.0` (the OCS-8RU build packages the hal under both names); not used by the ocs-molex image |
| `libsai-ocs-mlx-1.1.0` | sonic-mlx-debs `sai/` 2539466 (unchanged since `ocs-320`); bundles libhalapi from hal dd49a8df and liboplkocs mgmt-lib de19e2b4 (OCS320 proposal rule, four-axis correction, PD global-drift check, IL history record line; correction-max-travel default 0.050 deg; ocs-monitor-cv 0.13.0) |
| `allied-vision-1.0.4` | shasta `debian/allied-vision` 50591494 with libocs_monitor_cv.so 0.13.0 (md5 11d6dca5), which this liboplkocs needs |

Built only: not yet run on a unit. Do not use these debs on a 544 / QOCS144.
