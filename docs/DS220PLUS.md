# Synology DS220+ (geminilake) — 0029 source candidate

The DS220+ uses an Intel Celeron J4025: Synology platform `geminilake`, x86-64,
kernel 4.4. The published 0028 SPK is `epyc7002` only and cannot be used on it.
Source version 0029 adds `geminilake` as a build target.

**Status: not built, not installed and not tested on a DS220+.** All live
evidence in this repository comes from an Xpenology/Arc SA6400. Do not rely on
this build for protection until the checks below pass on your NAS.

## Check the NAS first

Over SSH, with the UPS data cable connected:

```console
uname -a
grep -E 'productversion|buildnumber' /etc.defaults/VERSION
systemctl --version | head -1
grep -l 2b89 /sys/bus/usb/devices/*/idVendor
cat /sys/bus/usb/devices/*/serial
```

Required: `x86_64` and a single `synology_geminilake_...` token, DSM 7.2.2-72806
or newer, systemd 219, one `2b89` device and the serial `DC600`. The serial is
checked exactly; a US3000 reporting another serial is refused by this package.

## Build

On an x86-64 Linux machine (or a host whose Docker runs `linux/amd64`), from the
checkout root. The archives downloaded from Synology total about 2.3 GB.

```console
PROJECT_ROOT=$(pwd -P)
CACHE_NAME=nut-us3000-0029-geminilake-base
/bin/sh spk/scripts/fetch-verify-sources.sh "$PROJECT_ROOT/artifacts"
/bin/sh spk/scripts/prepare-build-env.sh "$PROJECT_ROOT" "$CACHE_NAME" geminilake
OUTPUT_DIR=$(mktemp -d "$PROJECT_ROOT/artifacts/geminilake.XXXXXX")
/bin/sh spk/scripts/build-release.sh "$PROJECT_ROOT" "$CACHE_NAME" "$OUTPUT_DIR" geminilake
```

Success ends with `RELEASE_BUILD_0029_COMPLETE` and produces
`nut-us3000_geminilake-7.2_2.8.5-0029.spk`.

## Install and verify

Follow the [README](../README.md) for the firewall rule, manual installation and
DSM UPS settings. References to Arc do not apply to a DS220+.

1. Confirm that DSM Device Information shows UGREEN US3000, connected, with a
   current charge value.
2. Perform the README's USB reconnect check.
3. Reboot once and confirm that monitoring returns without manual action.
4. Before relying on it, plan a supervised mains-loss test with backups in place.

The package card keeps a yellow "DSM environment not yet verified" badge on a
DS220+. This is expected and does not block startup.

## Toolchain evidence

The pinned spksrc commit supplies `syno-geminilake-7.2` with the same GCC 12.2.0,
glibc 2.36 and target triple as `syno-epyc7002-7.2`. In
`spk/sources/synology-toolkit-geminilake.md5`, the toolchain and `dev` MD5 values
match that commit's digests. The `env` MD5 was computed from Synology's HTTPS
download on 2026-12-16; no independent published checksum was found for it.
