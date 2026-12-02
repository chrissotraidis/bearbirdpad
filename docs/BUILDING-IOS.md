# Building BearBirdPad for iOS

BearBirdPad builds BanjoRecomp as a native arm64 iPhone/iPad app. The repository never contains or downloads Banjo-Kazooie ROM data. You must supply your own complete NTSC-U 1.0 cartridge dump for the local full-game build and again on first launch.

## Get the source

Players don't need these steps: [PadMint](https://github.com/chrissotraidis/padmint) builds BearBirdPad for them (see [Get BearBirdPad](../README.md#get-bearbirdpad)).

You need:

- an Apple-silicon Mac with Xcode and its command-line tools;
- [Homebrew](https://brew.sh);
- an Apple ID configured in Xcode for physical-device signing; and
- your own legally acquired Banjo-Kazooie NTSC-U 1.0 cartridge dump.

```sh
git clone https://github.com/chrissotraidis/bearbirdpad.git
cd bearbirdpad
```

Before publishing or sharing a build, follow the [release checklist](RELEASE_CHECKLIST.md).

## Verified toolchain

- macOS on Apple silicon
- Xcode 26.6 (17F113), iPhoneOS SDK 26.5
- CMake 3.24 or newer, Ninja, Git, Rust/Cargo, and standard macOS command-line tools
- iOS 16.0 deployment target

Install the command-line prerequisites with Homebrew if needed:

```sh
brew install cmake ninja rust llvm lld
```

Install the iOS platform and Metal toolchain from Xcode Settings > Components. Accept the Xcode license and open Xcode once before using command-line builds.

## Full local build

From the repository root:

```sh
scripts/fetch-sources.sh
scripts/build-host-tools.sh
scripts/prepare-generated.sh "/absolute/path/to/Banjo-Kazooie (USA).n64"
scripts/build-ios.sh --device --app --config Release
```

`prepare-generated.sh` accepts `.z64`, `.v64`, or `.n64` byte order, requires the complete 16 MiB NTSC-U 1.0 image, verifies retail XXH3-64 `1B67585D56E07F8C`, and verifies the decompressed build input SHA-1 `1fb13cad402518d3ae9a8dc4b52c5c54b2a4adc7`. It uses Homebrew LLVM and lld for the MIPS patch sources because Apple's Clang does not support the required target flags. It writes only under ignored `sources/` and `build-*` paths.

The unsigned device app is:

```text
build-ios-app-device/Release/BanjoRecompiled.app
```

The build-time ROM and generated source files are not copied into the app. BearBirdPad still asks the user to import a legally obtained retail ROM on first launch; the same runtime hash gate validates it.

## Simulator

Build the arm64 Simulator app:

```sh
scripts/build-ios.sh --simulator --app --config Release
xcrun simctl install booted build-ios-app-simulator/Release/BanjoRecompiled.app
xcrun simctl launch booted com.chrissotraidis.bearbirdpad
```

Simulator proves UI, import, rendering, input, and lifecycle behavior. It does not provide valid iPhone/iPad FPS, memory, thermal, speaker, controller, interruption, or watchdog evidence; use the physical matrix in [perf-baseline.md](perf-baseline.md) and [STATUS.md](STATUS.md).

## Personal-team signing and device install

Find the Team ID shown for your Apple account in Xcode, then build with it:

```sh
DEVELOPMENT_TEAM=XXXXXXXXXX \
  scripts/build-ios.sh --device --app --config Release
```

Connect and trust the device, enable Developer Mode, then install the signed app:

```sh
xcrun devicectl device install app \
  --device '<device-name-or-UDID>' \
  build-ios-app-device/Release/BanjoRecompiled.app
```

Before distribution, require both a valid signature and embedded provisioning profile:

```sh
REQUIRE_SIGNED=1 \
  scripts/package-audit.sh build-ios-app-device/Release/BanjoRecompiled.app
```

Free personal-team provisioning expires and has capability limits. Rebuild or re-sign when the profile expires.

## IPA packaging

Create the ROM-free unsigned archive:

```sh
scripts/package-ios.sh \
  build-ios-app-device/Release/BanjoRecompiled.app \
  build/release/BearBirdPad-0.1.0-unsigned.ipa
```

The script audits the app before wrapping `Payload/BanjoRecompiled.app`, adds
BearBirdPad's rights notices and the discovered dependency license files,
normalizes archive timestamps and entry order, verifies the ZIP, and prints its
SHA-256. Packaging the same app bundle twice therefore produces the same IPA
bytes. An unsigned IPA cannot install directly: a personal-team workflow or
sideloading tool must sign it for the destination device. To package an
already signed app, set `REQUIRE_SIGNED=1`; the audit rejects ad-hoc
signatures, missing or undecodable provisioning profiles, and signing Team IDs
that do not match the embedded profile.

When `DEVELOPMENT_TEAM` is not set, the build script removes stale
`_CodeSignature` and `embedded.mobileprovision` entries from that build
output. The package audit also rejects incomplete or invalid signing material,
so an old signed build cannot be mislabeled as a clean unsigned archive.

Never add a ROM, generated source, save, mod, provisioning profile, certificate, or Instruments trace to Git.

## ROM-free CI mode

CI intentionally cannot build the full game without private generated inputs. Its public path proves the pinned source/patch graph, host tools, iOS toolchain, bundle generation, package audit, and archive creation with a small Metal/SDL stub:

```sh
scripts/fetch-sources.sh
scripts/build-host-tools.sh
scripts/build-ios.sh --simulator --stub --config Release
scripts/package-audit.sh \
  build-ios-ci-stub-simulator/Release-iphonesimulator/BearBirdPadCIStub.app
```

The full-game Release build remains a local, user-ROM-derived operation. CI must never substitute, download, or publish those inputs.

## Reproducible and game-data safe

```mermaid
flowchart LR
    A["BearBirdPad scripts"] --> B["Pinned upstream source"]
    B --> C["Maintained iOS patches"]
    D["Your supported ROM"] --> E["Ignored local code generation"]
    C --> F["Local iOS build"]
    E --> F
    F --> G["Audited app or IPA without ROM files"]
    H["Your supported ROM in Files"] --> I["Private app container"]
    G --> J["Install"]
    I --> J
    J --> K["Gameplay and persistent saves"]
```

Unlike an emulator, BanjoRecomp uses a supported ROM locally to generate part
of the build input. `scripts/prepare-generated.sh` writes that material only
under ignored source/build directories. The package audit rejects original
ROM files, known ROM digests, generated-source paths, and signing mistakes
before an app or IPA is accepted.

The compiled program necessarily contains recompiled game code, as upstream
BanjoRecomp builds do. “ROM-free” here means the repository and packaged app
do not contain the user's ROM file or the generated-source files; it is not a
claim about rights in the original game.

## Project map

| Path | Purpose |
|---|---|
| [`scripts/build-ios.sh`](../scripts/build-ios.sh) | Complete Simulator or device build |
| [`scripts/package-ios.sh`](../scripts/package-ios.sh) | Deterministic IPA creation after package audit |
| [`scripts/check-repo-safety.sh`](../scripts/check-repo-safety.sh) | Fast tracked-asset, history, patch, script, and documentation gate |
| [`patches/`](../patches/) | BearBirdPad changes replayed onto pinned upstream source |
| [`ios/`](../ios/) | Native iOS shell, Files integration, lifecycle, and touch overlay |
| [`docs/BUILDING-IOS.md`](BUILDING-IOS.md) | Full build, signing, installation, and testing guide |
| [`docs/INSTALL_IPA.md`](INSTALL_IPA.md) | Developer-preview IPA installation and safe updates |
| [`docs/RELEASE_CHECKLIST.md`](RELEASE_CHECKLIST.md) | Source and IPA publication gates |
| [`docs/TOUCH-CONTROLS.md`](TOUCH-CONTROLS.md) | Touch layout and editor contract |
| [`docs/STATUS.md`](STATUS.md) | Current physical-device evidence and open checks |
| [`ref/`](../ref/) | Ignored local reference area; only its safety README is tracked |

Generated source trees, build directories, artifacts, ROMs, saves, device
backups, and ROM-derived data are ignored and must never be committed.
