# AEZ NEXUS

<p align="center">
  <img src="assets/nexus-mark.svg" width="220" alt="AEZ NEXUS red and black emblem"/>
</p>

<h3 align="center">YOUR AI. YOUR DEVICE. YOUR RULES.</h3>

AEZ NEXUS is an AEZ-branded Android personal-agent project based on the open-source Operit Android agent.

## Identity
- **Primary palette:** AEZ red (#ED1725) and deep black (#050505)
- **Project mark:** [assets/nexus-mark.svg](assets/nexus-mark.svg)
- **Intended app name:** AEZ NEXUS

## Upstream source
- Project: https://github.com/AAswordman/Operit
- This repository's GitHub Actions workflow checks out the upstream Operit source at build time.
- Upstream source and its license/notices are retained in the upstream repository. Review its current license and third-party notices before redistributing modified binaries.

## Build status and scope
The Android workflow builds a debug APK from Operit's current `main` branch and changes the visible application label to **AEZ NEXUS**. This is an initial integration build, not a completed personal-agent rebrand.

The following work remains before a release: app icon and in-app visual identity, package/application ID decision, Persian localization, personal-agent defaults and memory setup, device testing, dependency/license review, and release signing. No release-ready status is claimed.

## Device target
Poco X3 Pro, Android 12, 6 GB RAM. Model speed, thermal behavior, automation reliability, and memory use must be validated on the physical device.

## Safety and permissions
Accessibility, screen interaction, file access, microphone, and other system capabilities must be enabled by the device owner through Android's permission settings. Keep sensitive actions behind explicit user approval.
