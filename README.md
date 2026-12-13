# sonic-libmlx
Molex SAI/OTAI and HAL libraries

Each directory contains debian packages needed to build SONiC sonic-ot-molex platform

## Branch ocs-320-hongruz (OCS320 / OCS-8RU vendor debs, hal `platform` line)

Build an image with `MOLEX_DEV_TYPE=ocs-320-hongruz` (OCS320, platform `x86_64-ocs-molex_ocs-8ru-r0`, hwsku `OCS-8RU`).
The 544 / QOCS144 set is the branch `ocs-544-hongruz`. Branched from `ocs-320` (d0e6a77), which stays as it is. Not a
release branch.

All five debs are the set of image `ocs.20261212-finalchk2`, which runs on OCS320 #3 (experiments 23-53 of the monitor
integration test plan). Sources: sonic-mlx-debs `ocs-320-hongruz` 4bac754 (2026-12-13) with shasta `ocs-hongruz` b124b05d:
mgmt-lib 701903a (the build used a tree identical to it), cli 19491cbf, thirdparty d57283ff / camera-lib 1ab84f20
(ocs-monitor-cv 0.16.0), debian a7744c52, util-lib 16e2e780, util-lib-cpp aa1a6ca0, dsc-lib 6b7dbfc4, cfg fae6c759.
hal is 0cf7c302: our four monitor commits rebased onto `platform` 143d7698. That rebase is not pushed; hal `ocs-hongruz`
(d9d2d95d, the pin of b124b05d) has the same four commits on the older `platform` base. Built with
`sonic-mlx-debs-build.sh ocs-molex OCS-8RU all` against the SAI headers of sonic-buildimage-molex (SAI 382df82).

md5: hal 6d702d7e, platform client 09e95afa, libsai cbdfc167, allied-vision 10ed54c7. Inside: hal binary bd2f7b68 (family CARMEL),
liboplkocs.so 5133e85e, libsai.so e775e6eb.

| deb | what |
|---|---|
| `libhal-mlx-ocs-molex-1.1.0` | hal 0cf7c302: OCS320 hal, `/etc/RegisterFile-OCS320.cfg`; halcli with the ocs-monitor and camera commands; the monitor tables on the second flash, with a slot for the photodiode connection table |
| `libhalplatformclient-mlx-1.1.0` | sonic-mlx-debs `platform/` HalPlatformApi client, built with the same hal |
| `libhal-mlx-model-1.1.0` | the OCS-8RU build packages the hal under both names; not used by the ocs-molex image |
| `libsai-ocs-mlx-1.1.0` | sonic-mlx-debs `sai/` of 4bac754: the correction queue records the check after each walk ("final", "final_delta_il"), on top of the alarm-clear fix; bundles liboplkocs of mgmt-lib 701903a: ocs-monitor-cv 0.16.0 (temperature models as two segments), find-exposure for the two-stage detector with a new search at 1.5 % of the connections out of range, monitor tables from the flash, a round right after a walk judges it, walk-axis-mode line (default axis), and two hangs around a correction walk fixed |
| `allied-vision-1.0.6` | shasta `debian/allied-vision` a7744c52 with libocs_monitor_cv.so 0.16.0 (md5 02be2834), which this liboplkocs needs. Build with `ALLIEDVISION_VERSION=1.0.6` unless the SONiC tree already defaults to it. 1.0.5 (0.15.0) is in this branch's history (2436295) |

The earlier sets are in this branch's history: 2436295 (0.15.0, hal on `platform` 5c0aac1c) and 9c85c58. Do not use these debs
on a 544 / QOCS144.
