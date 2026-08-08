# Pulse

(Formerly "Coinbar", then merged with "zonebar" — renamed to Pulse in commit
`61f3ea9`; bundle id `com.samirettali.pulse`.)

The bundle id was `com.settali.pulse` — an old username, not a domain — until
2026-08-07. Changing it cost nothing: settings are a YAML file, not
`UserDefaults`, and there is no Keychain item or TCC grant keyed to it.

macOS menu bar app showing live prices and clocks: Binance spot/futures,
Hyperliquid perps/spot, Yahoo Finance symbols, and IANA timezone clocks. Items
are configured from the popup and persisted as YAML in
`~/.config/pulse/config.yaml` — there are no `UserDefaults` and no Keychain
items, so the bundle id carries no state.

## Build & run

- Plain SwiftPM (no Xcode project): `make bundle` builds and assembles
  `dist/Pulse.app`, `make run` also launches it, `make dev` does an unoptimised
  build and replaces the running copy. `Packaging/Info.plist` is copied into the
  bundle by the Makefile — `LSUIElement` lives there, so a bare `swift run`
  binary is not quite the shipped app.
  - The Xcode project (`Coinbar.xcodeproj`) and `scripts/build-release.sh` were
    removed when signing was set up: they carried nothing SwiftPM couldn't do
    (no asset catalog, no icon, one dependency) and kept the build settings in a
    hand-written `project.pbxproj`.
  - Quitting before relaunching is not optional, hence the `pkill` in `run` and
    `dev`: two instances mean two menu bar items with their own websocket
    connections, and `open` on a running app of the same bundle id just
    activates it, so you would be testing the old binary.
- **Signing, notarisation, DMG and cask** follow the shared setup documented in
  the `macos-app-release` skill (Developer ID on dev builds too, hardened
  runtime always, app and DMG notarised separately, releases built locally so
  the key never reaches CI). `make release` → `dist/Pulse-<version>.dmg`, where
  `<version>` is `CFBundleShortVersionString` from `Packaging/Info.plist`. Only
  what is specific to Pulse is repeated here:
  - **No entitlements file.** Pulse only opens outgoing connections, which the
    hardened runtime allows unclaimed, and it is not sandboxed (so no
    `com.apple.security.network.client` either). Add `--entitlements` back to
    the `codesign` line the day it needs one.
  - `Packaging/make-dmg.sh` is a copy of the canonical one in the skill;
    `/Volumes/Pulse` is the volume it lays out.
  - The old `release.yml`, which published an unsigned zip on every tag, was
    removed when signing was set up. `.github/workflows/build.yml` is a compile
    check only.

## Non-obvious decisions

- **No app icon.** Pulse is `LSUIElement`, so the only place an icon would show
  is the Finder/DMG listing; there has never been one and the bundle ships
  without `CFBundleIconFile`.
- **Font**: `AppFont` prefers "JetBrainsMono Nerd Font" if it happens to be
  installed and falls back to the system monospaced face. The font is *not*
  bundled — the menu bar item is expected to match the user's terminal.
