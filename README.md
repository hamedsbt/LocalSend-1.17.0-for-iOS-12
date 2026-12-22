# LocalSend for iOS 12

An unofficial legacy iOS build of [LocalSend](https://github.com/localsend/localsend), based on version **1.17.0**.

This project aims to bring LocalSend file-sharing capabilities to older iPhones and iPads running iOS 12.

## Features

- Send and receive files between iOS, Android, Windows, macOS and Linux.
- Transfer files over a local network without an internet connection.
- No external server required.
- HTTPS-encrypted local communication.
- Built from the official LocalSend source code.
- Automated IPA builds using GitHub Actions.
- Fake-signing with `ldid` for compatibility with supported jailbroken devices.

## Compatibility

| Component | Target |
|---|---|
| LocalSend | 1.17.0 |
| iOS | 12.0 and later (intended) |
| Architecture | ARM64 |
| Build system | Flutter |
| Signing | ldid (fake-signing) |

**Note:** The ShareExtension is excluded from the packaged application to avoid compatibility issues with older iOS versions. Sharing through the iOS system Share Sheet may therefore be unavailable. Use LocalSend's built-in interface.

## Download

Visit the [Releases](../../releases) page to download the latest available IPA.

The release includes:
- LocalSend IPA
- SHA256 checksum

## Installation

This IPA is fake-signed using `ldid`. It is not signed with an Apple-issued development or distribution certificate.

Installation requires a compatible jailbroken device with an appropriate installation environment, such as AppSync Unified and App Installer (`appinst`).

1. Download the IPA from Releases.
2. Transfer it to your iPhone.
3. Install it using a compatible IPA installer.
4. Launch LocalSend.

Installation on stock, non-jailbroken iOS devices is not supported by this build.

## Building

Builds are automated using GitHub Actions.

To trigger a build manually:

1. Open the repository's Actions tab.
2. Select the iOS build workflow.
3. Select Run workflow.
4. Wait for the build to complete.
5. Download the generated IPA artifact.

Tagged releases can also trigger automated builds.

## Disclaimer

This is an unofficial community project and is not affiliated with, endorsed by, or supported by the official LocalSend developers.

LocalSend is developed by its original authors. All original trademarks, copyrights and licenses remain with their respective owners.

Please refer to the [official LocalSend repository](https://github.com/localsend/localsend) for the original project and source code.

Use at your own risk.
