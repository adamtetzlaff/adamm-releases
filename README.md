# adamm releases

Release builds of adamm, a macOS app for running and supervising coding agents. This repository holds no source code. It only mirrors the releases, so the app can be downloaded without a GitHub login.

Download the latest zip from [Releases](https://github.com/adamtetzlaff/adamm-releases/releases). Each release lists the install steps and a SHA-256 checksum.

The app needs macOS 26 or later. From 0.0.2 on, it is signed with a Developer ID and notarized by Apple, so macOS opens it without a warning.

Release 0.0.1 is signed ad hoc and not notarized. If you install that one, remove the quarantine flag once:

```sh
xattr -dr com.apple.quarantine /Applications/Adamm.app
```
