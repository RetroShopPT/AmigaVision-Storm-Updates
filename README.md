# AmigaVision Storm Edition updates

This public repository hosts the signed Sparkle appcast and macOS release archives for AmigaVision Storm Edition.

- Update feed: https://raw.githubusercontent.com/RetroShopPT/AmigaVision-Storm-Updates/main/appcast.xml
- Release downloads: https://github.com/RetroShopPT/AmigaVision-Storm-Updates/releases
- Supported build: Apple silicon, macOS 14 or later

The AmigaVision Storm Edition source and engineering notes remain in the private `RetroShopPT/AmigaRecompKit` repository. The public releases contain the diagnostic app only. No Kickstart ROMs, Workbench images, game images or user collection media are distributed here.

Update archives and the appcast are signed with Sparkle EdDSA. Use the files published in this repository's GitHub Releases.

## Security note

The 0.2.0 prerelease is ad-hoc signed and not notarized. macOS Gatekeeper may warn when opening it. Developer ID signing and notarization are needed before general distribution.