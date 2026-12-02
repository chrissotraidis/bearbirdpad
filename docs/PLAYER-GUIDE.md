# BearBirdPad player guide

First launch, touch controls, saves and what works, in detail. Start with the [README](../README.md) to get BearBirdPad.

## Gameplay on iPad

![BearBirdPad running Banjo-Kazooie on a physical iPad with its touch controller](readme/bearbirdpad-ipad-gameplay.jpg)

These captures are from the physical iPad build.
Game data was supplied locally and is not part of this repository.

<table>
  <tr>
    <td width="50%">
      <img src="readme/bearbirdpad-ipad-dialogue.jpg" alt="Banjo speaking with Nipper while the touch controller remains visible"><br>
      <sub><strong>World interaction.</strong> Dialogue and camera framing remain readable while the touch controller stays available.</sub>
    </td>
    <td width="50%">
      <img src="readme/bearbirdpad-ipad-flight.jpg" alt="Banjo and Kazooie flying over Treasure Trove Cove using the iPad touch controller"><br>
      <sub><strong>Aerial exploration.</strong> The full virtual N64 layout supports flying and traversal.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="readme/bearbirdpad-ipad-underwater.jpg" alt="Banjo and Kazooie swimming underwater using the iPad touch controller"><br>
      <sub><strong>Underwater traversal.</strong> Analog movement and action controls remain accessible while swimming.</sub>
    </td>
    <td width="50%">
      <img src="readme/bearbirdpad-ipad-talon-trot.jpg" alt="Banjo and Kazooie using Talon Trot with the iPad touch controller"><br>
      <sub><strong>Talon Trot.</strong> Simultaneous touch input supports compound moves and faster traversal.</sub>
    </td>
  </tr>
</table>

## First launch

BearBirdPad never downloads or bundles game data.

You do **not** need to create or wait for a BearBirdPad Documents folder. Before
launching the app, save your ROM anywhere already available in Files, such as
**Downloads**, **iCloud Drive**, or another Files provider.

1. Launch BearBirdPad.
2. Tap **Load ROM** in the launcher. This opens Apple's Files picker.
3. Select your legally acquired Banjo-Kazooie NTSC-U 1.0 ROM.
4. Wait for validation to finish, then choose **Start Game**.
5. On later launches, BearBirdPad validates and reuses the stored local ROM.

`.z64`, `.v64`, and `.n64` byte orders are accepted. The selected ROM remains
wherever you originally kept it; BearBirdPad also stores its own private copy
under `Documents/BanjoRecompiled/`. That app folder is useful for saves and
backups after setup, but its visibility in Files is not required for the
**Load ROM** picker to work.

### If Load ROM does not respond

First force-quit BearBirdPad, reopen it, and tap **Load ROM** once. If the Files
picker still does not appear, report:

- the iPhone or iPad model and iOS/iPadOS version;
- the exact signing/install method, including whether the IPA is running inside
  a container app rather than as a normally installed app;
- whether **Controls** and **Settings** respond; and
- a short screen recording showing the tap.

If **Controls** and **Settings** also ignore taps, that points to a general touch
or display-coordinate problem. If only **Load ROM** fails, that points to the
iOS document-picker bridge. A missing BearBirdPad folder in Files by itself
does not identify either problem and should not block ROM selection.

## Touch controls

BearBirdPad provides every standard N64 input needed for play:

- a virtual analog stick;
- A, B, Start, L, R, and two independently tracked Z targets;
- four C buttons and an optional D-pad;
- simultaneous multi-touch for moves such as Z-plus-C combinations; and
- a persistent `•••` menu button kept inside the current safe area.

Open **Settings → Controls → Customize Touch Layout** while the game is
running to move, resize, hide, show, or reset controls. Phone and tablet
layouts are intentionally stored in separate `phone-v1` and `tablet-v1`
profiles. Editing one device class does not overwrite the other.

See [`docs/TOUCH-CONTROLS.md`](TOUCH-CONTROLS.md) for the editor contract
and visibility rules.

## Saves and settings

Saves live in the app's Files-visible Documents container and are written with
primary and backup files. Installing a new build **over the existing app**
preserves that container, including:

- `Documents/BanjoRecompiled/saves/`;
- the stored ROM and texture packs; and
- gameplay configuration.

Do not delete the app before updating: iOS removes its container when the app
is deleted. Back up the `saves` directory before changing bundle identifiers,
re-signing with an incompatible identity, or removing the installation.

Touch-layout preferences also survive in-place updates, but phone and tablet
geometry stays separate so an iPad layout cannot distort the iPhone controls.

## What works

| Area | Current result |
|---|---|
| Native app | Universal arm64 iPhone/iPad app with an iOS 16.0 deployment target |
| Rendering | Plume/RT64 Metal rendering in Simulator and on physical iPhone/iPad |
| Game setup | NTSC-U 1.0 validation and Files import for `.z64`, `.v64`, and `.n64` |
| Touch | Simultaneous N64 controls, safe-area menu access, and separate customizable phone/tablet layouts |
| Controllers | SDL2 MFi, PlayStation, and Xbox input with stale-handle cleanup, stable slots, held-input release, reconnect, and foreground reconciliation |
| Saves | Files-visible save/backup files, transfer between devices, and in-place update persistence |
| Mods | `.rtz` texture-pack import through Files or the Mods picker |
| Lifecycle | Rendering, configuration, save flushing, and audio recovery are integrated with app backgrounding |
| Packaging | Deterministic IPA wrapping with ROM, generated-source, and signing audits |

For the exact evidence and remaining device matrix, see
[`docs/STATUS.md`](STATUS.md). Texture-pack setup is documented in
[`docs/TEXTURE-PACKS.md`](TEXTURE-PACKS.md).
