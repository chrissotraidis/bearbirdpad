# BearBirdPad

<p align="center">
  <img src="ios/app/BearBirdPadIcon.png" width="128" height="128" alt="BearBirdPad app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 16+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-16%2B-0A84FF?logo=apple">
  <img alt="Plume and RT64 on Metal" src="https://img.shields.io/badge/renderer-RT64%20on%20Metal-5E5CE6">
  <img alt="Statically recompiled game code" src="https://img.shields.io/badge/game%20code-static%20recompilation-FF9F0A">
  <img alt="Developer preview" src="https://img.shields.io/badge/status-developer%20preview-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build BearBirdPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the BearBirdPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Banjo-Kazooie on iPhone and iPad, rebuilt as a native app with Metal rendering.**
BearBirdPad brings customizable touch controls, controller support, Files-based
setup, persistent saves and texture packs to Banjo-Kazooie. Supply your own
Banjo-Kazooie (USA, NTSC-U 1.0) ROM.

BearBirdPad packages the full
[BanjoRecomp](https://github.com/BanjoRecomp/BanjoRecomp) source port as a
native iOS and iPadOS app. It renders through Plume/RT64 and Metal and includes
a landscape touch controller that can be moved, resized or simplified for each
device class. This repository contains the mobile integration, maintained
patches and reproducible build scripts. It contains no Banjo-Kazooie ROM, saves,
extracted assets or playable preconfigured build. See
[screenshots from a physical iPad](docs/PLAYER-GUIDE.md#gameplay-on-ipad).

> [!NOTE]
> **AI disclosure:** BearBirdPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns BearBirdPad's workflow, not the authorship of its upstream projects.

<a id="developer-preview"></a>
<a id="get-started"></a>
## Get BearBirdPad

Releases publish no playable app, because BearBirdPad contains code translated
from the game. [PadMint](https://github.com/chrissotraidis/padmint) makes your
own copy from your own ROM.

You need an Apple Silicon Mac with Xcode, [Homebrew](https://brew.sh), your own
Banjo-Kazooie (USA) ROM as `.z64`, `.v64` or `.n64`, and AltStore Classic,
SideStore or Sideloadly. Once, in Terminal:

```sh
xcodebuild -downloadComponent MetalToolchain
brew install cmake ninja rust
```

1. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and double-click `PadMint.command`.
2. Choose BearBirdPad and pick your ROM. PadMint builds BearBirdPad from this
   repository's latest release and saves an unsigned IPA in your Downloads
   folder.
3. Install the IPA with your sideloading tool.
4. Save your ROM anywhere in Files, such as Downloads or iCloud Drive. Open
   BearBirdPad, tap **Load ROM**, select the ROM and choose **Start Game** once
   it is checked. Later launches reuse BearBirdPad's private copy.

The IPA contains code translated from your ROM. Keep it for yourself and never
share it.

**Updating:** install the new copy over the old one with the same tool and
Apple ID, and your saves stay. Don't delete the app first, because iOS removes
its saves along with it.

**No Mac? Build it on a Windows PC (experimental).** PadMint 0.5.27 or newer
builds BearBirdPad for iPhone or iPad on Windows 11 (x64 or ARM64) from your own
ROM. Install Visual Studio 2022 Build Tools with **Desktop development with
C++**, then choose BearBirdPad in PadMint. PadMint downloads the game-free
BearBirdPad app from the release and adds the game code it builds from your file
on your PC. Nothing of yours is uploaded. Builds pass on Windows 11 ARM64, but a
Windows-built copy hasn't been played on a device yet. GitHub's Mac can't build
BearBirdPad, because that would mean uploading your game file. See the
[Windows module](docs/WINDOWS_MODULE.md).

**On Linux (experimental).** PadMint 0.5.34 or newer builds BearBirdPad for iPhone or iPad on Linux (x64 or ARM64) the same way, from your own Banjo-Kazooie (US) ROM. Install a C++ compiler first (`sudo apt install build-essential`, or `sudo dnf install gcc-c++`); PadMint checks for it, and for the libxml2 library its linker needs, before downloading anything. On 8 November PadMint 0.5.34 built it from the v0.3.0 release on Debian 12 ARM64 (34 s) and x86-64 (841 s, under Rosetta), in clean containers on a Mac; a Linux-built copy has not yet been played on a device. Installing the IPA still needs a Windows PC or Mac, because Sideloadly has no Linux version.

First launch, touch controls, saves and texture packs are covered in the
[player guide](docs/PLAYER-GUIDE.md).

## Current status

BearBirdPad 0.3.2 is the current release. When an iPad shows BearBirdPad on a
TV or monitor, the game now comes up the right way up, fills the screen and no
longer stutters on a 60 Hz TV. In November 2026 a build from that commit was
installed over the previous build on an iPad Pro connected to a 1280×720 TV,
with saves kept, and played with a controller.

Development builds have been signed, installed and played on a 12.9-inch iPad
Pro (6th generation) running iPadOS 26.5.2 and an iPhone 14 running iOS 26.5.2.
On those devices, ROM loading, Metal gameplay, touch input, settings, separate
phone and tablet layouts, save transfer and reload, and in-place updates that
keep saves have been checked. The build is stable in regular playtesting.

Still open: physical Bluetooth and wired controller checks, sleep and
reconnect, controller mapping and two-controller play. There is no App Store or
TestFlight build.

See [project status](docs/STATUS.md) and the
[performance baseline](docs/perf-baseline.md).

## Frequently asked questions

<details>
<summary><strong>Where is the IPA?</strong></summary>

There is no public playable IPA. The app contains code translated from the
game, so PadMint builds your own from your ROM. The `ios-shell.ipa` on the
release page has no game code and is only what PadMint uses on Windows. See
[Get BearBirdPad](#get-bearbirdpad).

</details>

<details>
<summary><strong>Does this repository include Banjo-Kazooie?</strong></summary>

No. You must provide your own legally acquired supported ROM. Do not open
issues requesting game data or download links.

</details>

<details>
<summary><strong>Why is there no BearBirdPad folder in Files?</strong></summary>

You don't need that folder for first-time setup. Put the ROM in Downloads,
iCloud Drive or another Files location, then open BearBirdPad and tap **Load
ROM**. BearBirdPad creates its own `Documents/BanjoRecompiled/` storage after
launch. Some container-style sideloading methods expose an app's files
differently from a normal signed installation. If **Load ROM** doesn't respond,
see [these steps](docs/PLAYER-GUIDE.md#if-load-rom-does-not-respond).

</details>

<details>
<summary><strong>Will installing a new build erase my save?</strong></summary>

An in-place install with the same bundle identity keeps Documents and
preferences. Deleting the app does not. Back up
`Documents/BanjoRecompiled/saves/` before any destructive reinstall.

</details>

<details>
<summary><strong>Can I use the same touch layout on iPhone and iPad?</strong></summary>

BearBirdPad keeps separate phone and tablet profiles, so a comfortable iPad
layout can't produce overlapping or misplaced controls on iPhone. Open
**Settings → Controls → Customize Touch Layout** in game to move, resize, hide
or reset controls.

</details>

<details>
<summary><strong>Does it support controllers?</strong></summary>

Yes. MFi, PlayStation and Xbox controllers work through SDL2. Touch controls
hide when a controller with a left stick plus A, B and Start drives Player 1,
and **Show Touch Controls** brings them back.

</details>

<details>
<summary><strong>Does it support texture packs?</strong></summary>

Yes. BearBirdPad imports `.rtz` packs through Files and shows them in the Mods
menu. See [texture packs](docs/TEXTURE-PACKS.md).

</details>

<details>
<summary><strong>Is this an App Store or TestFlight release?</strong></summary>

No. App Store, TestFlight and third-party sideloading distribution each have
separate signing, review, account and compliance requirements.

</details>

## Report a problem

Use the structured
[bug report](https://github.com/chrissotraidis/bearbirdpad/issues/new/choose)
for gameplay or platform problems. Include your iPhone or iPad model and OS
version, how you signed and installed the app, the steps that led to the
problem and a screen recording when it helps. Report a sensitive vulnerability
as described in [Security](SECURITY.md).

Never attach or request game data, and never upload ROMs, saves or signing
material.

## Build and contribute

Development uses an Apple Silicon Mac with Xcode and its Metal toolchain, plus
Homebrew's CMake, Ninja, Rust, LLVM and lld. From a clone:

```sh
scripts/fetch-sources.sh
scripts/build-host-tools.sh
scripts/prepare-generated.sh "/absolute/path/to/Banjo-Kazooie (USA).n64"
scripts/build-ios.sh --simulator --app --config Release
```

ROMs and generated source stay in ignored folders. Run
`scripts/check-repo-safety.sh` before publishing. Read the
[contribution guide](CONTRIBUTING.md) before proposing a change.

[Build instructions](docs/BUILDING-IOS.md) · [Release checklist](docs/RELEASE_CHECKLIST.md) ·
[Touch controls](docs/TOUCH-CONTROLS.md) · [Upstream handoff](docs/UPSTREAM-HANDOFF.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for BearBirdPad and its sibling projects, such as KartPad, BlueWake
and MeleePad. Ask about setup, building with PadMint and installing, share how
it runs on your device, and hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/bearbirdpad/issues)
with your device, its OS version and the steps that led to it.

## License

BearBirdPad-owned software, scripts, patches, and documentation are licensed
under GPL-3.0-or-later. See [LICENSE](LICENSE),
[rights and licenses](RIGHTS_AND_LICENSES.md) and
[third-party notices](THIRD_PARTY_NOTICES.md). The gameplay screenshots, game
imagery, names, logos, and trademarks are not included in that license.

This project builds on BanjoRecomp, N64ModernRuntime, N64Recomp, RT64, Plume,
RecompFrontend, SDL, bk-decomp, and their contributors. All projects,
copyrights, and trademarks belong to their respective owners.

<a id="legal-and-acknowledgements"></a>
## Legal

BearBirdPad is an unofficial community project and is not affiliated with or
endorsed by Nintendo, Microsoft, Rare, or the BanjoRecomp project. It does not
provide the game, ROM downloads, saves, or extracted game data.
