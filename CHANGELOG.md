# Changelog

All notable changes to mchose-adv are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

The version lives in the `Makefile` (`VERSION ?=`) and is the single source of
truth: the binary reports it with `mchose-adv --version`, and the `PKGBUILD`
`pkgver` and each section below must be kept in step with it. Releases are
tagged `vX.Y.Z` on GitHub.

## [0.2.0] - Unreleased

### Added

- Support for MCHOSE Ace 60 Pro (`41e4:2103`), Ace 68-II (`41e4:2116`; SOCD
  verified, #6) and Mix 87-III (`3837:300d`; #4) — devices are matched through
  a known-device table instead of a single hardcoded ID (#2)
- `--version` flag on the binary; `install.sh` prints the version it installs
- `CHANGELOG.md` (this file); the version is defined once in the `Makefile`
- CI on GitHub Actions: build with gcc and clang under `-Werror`, run the test
  suite, smoke-check `--version`

### Changed

- Hardened udev rules: matching restricted to known product IDs and to
  `hidraw` only, plus `uinput` access for minimal systems (#5)
- `install.sh --uninstall` also removes system-wide files left by
  `sudo make install` (skipping anything owned by pacman), so switching
  between install methods cannot leave stale copies behind
- The installed systemd unit no longer restates `--retry 2`, which is already
  the daemon's default
- CI: `actions/checkout` updated to v7 (#8)

### Fixed

- HID usage → evdev keymap corrections and validation of the report length
  before acting on a frame (#1)
- `make install` and the packaged systemd unit used wrong paths (#5)

## [0.1.0] - 2026-09-12

Initial release.

### Added

- Userspace bridge that reads the MCHOSE advanced-key report (SOCD, RS, DKS,
  MT, TGL) from USB interface 2 and re-emits it as a normal virtual keyboard;
  strictly read-only toward the device
- MCHOSE Ace 68 -III (`3837:3003`); SOCD and RS verified on hardware
- Hotplug-safe: held keys are released on disconnect, and the daemon
  reconnects when the keyboard returns
- udev rule granting hidraw access for the bridge and the vendor web driver
- `install.sh` user-level installer (binary, systemd user service, optional
  udev rule) and `make install` for a system-wide install
