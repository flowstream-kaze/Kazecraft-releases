# Kazecraft releases

Release builds of the **Kazecraft** Android app. This repository holds only release files, no source code.

## Install

1. On the phone, open the latest release and download `kazecraft-<version>.apk`.
2. Open it and allow your browser or file manager to install apps when Android asks.
3. On first launch, enter your Kazecraft server's address. The phone needs to be on the same Tailscale network as the server.

Installed copies check for new versions about once a day and offer them in the app.

## Verify

Each release lists the APK's SHA-256 and the signing certificate. Every release is signed with the same certificate:

`239d8571eb2e092ceeffeced94c241c91622152de745422276ed6dfde4fa352d`

The app's updater only installs APKs that pass the size and checksum checks and are signed with this certificate.
