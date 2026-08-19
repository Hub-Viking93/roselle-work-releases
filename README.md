# Roselle Work — Releases

This repository exists for one purpose: to host the downloadable builds of
**Roselle Work** and the metadata its in-app updater reads.

It contains **no source code**, no screenshots and no business data. The
application source is private.

## Install Roselle Work

1. Open the [latest release](https://github.com/Hub-Viking93/roselle-work-releases/releases/latest).
2. Download `Roselle Work_<version>_universal.dmg`.
3. Open the DMG and drag **Roselle Work** to Applications.

That is the only manual download you should ever need. From then on Roselle
Work checks for new versions when it starts, and offers to install them.

### First launch

The app is ad-hoc signed rather than notarized by Apple, so on first launch
macOS will say it cannot verify the developer. Right-click the app in
Applications and choose **Open**, then confirm. This is only needed once.

## What each release contains

| Asset | Purpose |
|---|---|
| `Roselle Work_<version>_universal.dmg` | First-time install, Apple Silicon and Intel |
| `Roselle Work_universal.app.tar.gz` | The artifact the in-app updater downloads |
| `Roselle Work_universal.app.tar.gz.sig` | Signature the updater verifies before installing |
| `latest.json` | Update manifest the app reads |

Updates are cryptographically signed. Roselle Work refuses any update whose
signature does not match the public key compiled into the installed app, so a
tampered or substituted download cannot be installed.
