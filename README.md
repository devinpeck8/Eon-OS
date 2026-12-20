# EON OS

**EON OS 1.0 Alpha** is a lightweight, Debian 13 (Trixie)-based live operating-system prototype designed for the HP Chromebook 14A G5 (board: CAREENA).

The visual direction is macOS-inspired, with original EON branding: a dark violet desktop, clean top panel, application dock, file manager, settings, and a lightweight XFCE foundation.

## Build and publish

Every push to `main`, or manual run from **Actions → Build and Publish EON OS**, starts a clean Debian live-build pipeline.

On success, the workflow builds an amd64 hybrid live ISO, uploads it as a workflow artifact, and creates a GitHub prerelease with the ISO attached. The build explicitly selects Debian live-build mode and Debian mirrors so the Ubuntu runner does not accidentally use Ubuntu package repositories.

The ISO is named `EON-OS-1.0-alpha-amd64.iso`.

## Target hardware

- HP Chromebook 14A G5 / CAREENA
- AMD A4-9120C (Stoney Ridge), Radeon R4
- 4 GB RAM
- 32 GB eMMC

## First boot

This is a **live USB prototype**, not an installer. Boot the ISO in UEFI mode and select the live session. It does not repartition or install to internal storage.

Chromebook firmware configuration varies. CAREENA is listed by MrChromebox as supporting UEFI Full ROM, but firmware flashing and write-protection changes are deliberately outside this project workflow. Do not flash firmware as part of testing this ISO.

Hardware support must be validated on the actual Chromebook. In particular, test Wi-Fi, audio, touchpad, brightness, suspend/resume, and internal eMMC visibility before considering an installation.

## Build stack

- Debian 13 Trixie
- Debian live-build
- amd64 / x86-64
- XFCE 4, LightDM, NetworkManager
- Plank dock
- AMD open-source graphics stack and Debian firmware packages

## Project status

Early alpha. The first goal is a reliable bootable live desktop. This is not a replacement for ChromeOS yet, and successful ISO compilation does not guarantee every Chromebook device works.
