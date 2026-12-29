# AEZ NEXUS

<p align="center">
  <img src="assets/nexus-mark.svg" width="220" alt="AEZ NEXUS red and black emblem"/>
</p>

<h3 align="center">YOUR AI. YOUR DEVICE. YOUR RULES.</h3>

AEZ NEXUS is an AEZ-branded Android assistant built around the open-source Orion Android agent.

## Identity
- **Primary palette:** AEZ red (#ED1725) and deep black (#050505)
- **Project mark:** [assets/nexus-mark.svg](assets/nexus-mark.svg)
- **App name:** AEZ NEXUS

## Source
The upstream Orion project is linked as a Git submodule at `upstream/orion`, pinned to commit `812fc9543cce1fcd347172705e9bf122e0b2465c`.

Clone with source:
```bash
git clone --recurse-submodules https://github.com/ahmadeydizadeh90-lang/AEZ_NEXUS.git
```

## Current upstream capabilities (subject to device testing)
- Local GGUF model inference through llama.cpp
- Android Accessibility-based app interaction, requiring the user to enable the service
- Screen understanding and multi-step task orchestration
- Local memory and voice input/output
- Model download and management

## Android build
A GitHub Actions workflow builds a debug APK from the pinned upstream source and uploads it as an artifact: **Actions → AEZ NEXUS Android Build → Artifacts**.

The workflow currently changes the visible app label to **AEZ NEXUS**. The full in-app visual rebrand, launcher icon replacement, package ID change, and release signing are still pending. No APK is claimed until the workflow succeeds.

## Initial device target
Poco X3 Pro, Android 12, 6 GB RAM. Real-world model speed, thermal behavior, and memory use need on-device validation.

## Upstream and license
- Upstream: https://github.com/KurianTonyAloor/orion
- Upstream project declares **Apache License 2.0**. Its original license and notices must be retained with the source.
