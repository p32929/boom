# Changelog

All notable changes to Boom, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions match the GitHub releases (Mac) and the OpenStore listing (Android).

## [Unreleased]

### Changed

- Docs: README rewritten in plain English with screenshots, a share and support footer, and links to more apps on OpenStore; Sponsor button added.

## [Android 2.0] - 2026-11-26

Boom for Android, released as an APK through OpenStore (it is not built from this repository).

### Added

- New Android app that closes every background app in one tap, using Shizuku.
- Protect the apps you never want closed; everything else goes.
- Fresh design, with all extra options off by default.

## [1.2] - 2026-01-18

### Added

- Force Restart: closes every app, then restarts the Mac.

### Fixed

- Apps no longer come back after Force Shut Down or Force Restart: their saved windows are cleared and macOS reopening windows at login is turned off first.
- Apps are now closed with a hard kill, so ones that ignore a normal quit still close.

## [1.1] - 2026-01-18

### Fixed

- Apps closed by Force Shut Down no longer reopen after the Mac starts again (saved app state is cleared before shutting down).

## [1.0] - 2026-01-18

### Added

- First release: a menu bar app with Force Close All, which force quits every app you opened while leaving Finder, the Dock and other system parts running.
- Force Shut Down: closes every app, then shuts the Mac down.
- Launch at Login option and an About window.
- Build script and a GitHub Actions workflow that publishes each release.
