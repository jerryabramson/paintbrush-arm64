# Paintbrush for Apple silicon

Paintbrush is a simple paint program for the Mac, in the spirit of the classic MacPaint and Microsoft Paint. This repository is a modified version of [Paintbrush 2.1](https://sourceforge.net/projects/paintbrush/) by Michael Schreiber, updated to build and run on current Macs.

![Paintbrush with its toolbox and a drawing window showing two rectangles](docs/screenshot.png)

## Download

Get the latest version from the [Releases page](https://github.com/jerryabramson/paintbrush-arm64/releases). The app is signed and notarized by Apple.

Unzip the download and drag Paintbrush to your Applications folder.

**Requirements:** a Mac with Apple silicon, running macOS 27 or later.

Automatic updates aren't set up for this version, so check the Releases page for new ones.

## Features

- Brush, eraser, airbrush, fill, line, curve, rectangle, rounded rectangle, ellipse, text, eyedropper, zoom and selection tools, plus a bomb that clears the canvas
- Opens and saves PNG, JPEG, GIF, BMP and TIFF images
- Resize, crop, flip and invert images
- Transparent selections

## What's different from the original

Changes made in December 2026, starting from Subversion revision 165:

- Release builds are native Apple silicon (`arm64`) and use the current macOS SDK
- Fixed the toolbox appearing as a solid black panel on recent versions of macOS
- Toolbox icons stay visible in Dark Mode
- Updated Sparkle to version 2.11.1

See [Changes.rtf](Changes.rtf) for release notes.

## Building

You need Xcode with the macOS 27 SDK or later. Sparkle is included, so there is nothing else to install.

1. Open `Paintbrush2.xcodeproj`.
2. In the Paintbrush target's **Signing & Capabilities** tab, choose your own team.
3. Select the **Paintbrush** scheme and press ⌘R.

To build from the command line without a signing certificate:

```sh
xcodebuild -scheme Paintbrush -configuration Release \
  -derivedDataPath build CODE_SIGN_IDENTITY=- DEVELOPMENT_TEAM= build
```

The app is then in `build/Build/Products/Release`.

## History

The commits up to and including "Clean up licensing across project" (2019) were imported from branch `2.1` of the original Subversion repository. Each one ends with a `git-svn-id` line giving its original revision.

## License

Paintbrush is Copyright © 2007–2019 Michael Schreiber.

It is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. It comes with no warranty. See [COPYING.txt](COPYING.txt) for the full license.

This is the same license as the latest revision of the original Subversion repository, and the changes made here are released under it too.

Some bundled code has its own terms, listed in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).
