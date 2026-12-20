# Trainer Companion — Firmware Distribution

Official, publicly downloadable **compiled firmware releases** for the Trainer Companion CrowPanel Advance 5.0 (ESP32-S3, 16 MB).

## Important
This repository is **distribution-only**. The source code and development workflow live in the separate private `Go-Grava/Trainer-Companion` repository. No signing private keys, BLE bonds, Wi-Fi credentials, diagnostic dumps containing secrets, or private source archives belong here.

**OTA installation is not yet enabled on deployed devices.** Initial migration from the existing USB-only factory partition scheme to native ESP-IDF A/B OTA must be verified on physical hardware before release. Do not flash firmware from this repository until release engineering has approved it.

## Release structure

- GitHub **Releases**: approved `crowpanel_companion.bin` application binaries, with matching immutable version tags.
- `channels/development.manifest` + `channels/development.manifest.sig`: current approved development update and its detached signature.
- `channels/stable.manifest` + `channels/stable.manifest.sig`: current approved stable update and its detached signature.

Channel manifests will be published **only after a compatible signed release exists**. No placeholder manifests or firmware binaries are distributed.

## Security
Every release manifest must be authenticated using an offline-protected P-256 signing key, and the ESP32 checks the manifest signature, hardware identifier, image size, application identity, version and firmware SHA-256. Downloads require certificate-validated HTTPS. The matching **public** verification key is embedded in the firmware; the **private** signing key must never be stored in this repository.

## Firmware updates
Once enabled and hardware-verified: open **Settings → Firmware Updates** on Trainer Companion to check for updates and approve installation. The firmware downloads into the inactive internal flash slot. The currently validated image is retained for automatic rollback if the new image fails first-boot health checks.

An SD card is optional for offline backups, **not required** for OTA or rollback.

## Status
Distribution repository initialized; signed release channel and firmware publishing are **not provisioned yet**. No firmware in this repository should be treated as a production-ready download without a tagged, approved release.
