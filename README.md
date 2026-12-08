# Lanes releases

Signed builds of [Lanes VPN](https://lanesvpn.com) for macOS, Windows and Android. This repository holds release
files only.

- Download: [lanesvpn.com](https://lanesvpn.com) or the [latest release](../../releases/latest).
- Lanes updates itself. From 0.9.8 it reads `https://lanesvpn.com/updates/latest.json` first and this repository's
  releases next. An update installs only when its Ed25519 signature checks against the release key built into the
  app, so neither the site nor this repository can push anything else.
- Every release carries the full source of the bundled sing-box engine (GPL-3.0) as `sing-box-*-src.tar.gz`.
