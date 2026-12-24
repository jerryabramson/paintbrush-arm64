# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

Paintbrush is a macOS paint app in Objective-C and AppKit, dating from 2007. This is a modified copy of branch `2.1` of the SourceForge Subversion project, updated for Apple silicon and current macOS.

## Build

```sh
xcodebuild -scheme Paintbrush -configuration Debug -derivedDataPath build build
```

- `build/` is ignored by Git.
- To build without a certificate, add `CODE_SIGN_IDENTITY=- DEVELOPMENT_TEAM=`.
- Many deprecation warnings are expected (old AppKit constants and methods).
- There are no working tests. The `Test` target needs SenTestingKit, which Xcode no longer includes, and its only test is commented out. Check changes by running the app.
- `Paintbrush-AppStore` is an old target that hasn't been updated or tested. It defines `APPSTORE`, which leaves out Sparkle and the "move to Applications" prompt.

## Architecture

- `SWDocument` (`NSDocument`) owns one image window: its `SWPaintView`, `SWImageDataSource` and `SWToolbox`.
- `SWImageDataSource` holds the pixels: `mainImage` is the picture, and `bufferImage` is an overlay for drawing in progress.
- `SWPaintView` draws both images.
- `SWToolboxController` is a singleton that runs the floating tool panel. It holds the current tool, colors, line width and fill style.
- `SWToolbox` is per document. It creates one instance of each tool and follows the controller's `currentTool` with key-value observing.
- `SWTool` is the base class for the tools (`SW*Tool`).
- `SWImageTools` has shared bitmap helpers. `SWAppController` handles app startup and app-wide menu actions.

To add a tool: subclass `SWTool`, import it in `SWToolList.h`, add it to `+[SWToolbox toolClassList]`, and add a button to the toolbox xib. The button cell's title must equal the tool's `-description`, because tools are looked up by that string.

## Things to watch for

- **Manual memory management.** The project doesn't use ARC. Balance `retain`, `release` and `autorelease`, and call `[super dealloc]`.
- **Draw within `[self bounds]`, not the rect passed to `drawRect:`.** Views no longer clip by default as of macOS 14, so that rect can be larger than the view. This once made a color well paint over the whole toolbox.
- **The toolbox always uses the light appearance**, because its icons were drawn for a light background.
- **The toolbox hides when the app isn't active.** Bring the app to the front before checking it.
- **Edit the xibs in `English.lproj`.** There are older copies of several of them at the top level.
- The code uses tabs, and new classes take the `SW` prefix.

## Versions and releases

- The version is `CURRENT_PROJECT_VERSION` in the Paintbrush target's Debug and Release settings. Keep the two the same.
- Also raise `CFBundleVersion` in `Info.plist` for each release. It is a `YYYYMMDD` date, and Sparkle compares it to decide which version is newer.
- Add release notes to `Changes.rtf`.
- To release: build Release, sign with a Developer ID certificate and the hardened runtime (Sparkle's nested helpers first, then the framework, then the app), notarize, staple, zip, and attach the zip to a GitHub release tagged `vX.Y`.
- `notarytool submit --wait` can exit 0 even if Apple rejects the app. Check that the status is `Accepted`.
- Sparkle's feed URL and DSA key in `Info.plist` are from the original project, so automatic updates don't work. Sparkle 2 needs a new feed and an EdDSA key.

## Licensing

- The project is GPL v3 or later (`COPYING.txt`). Start new source files with the same header as the existing ones.
- Keep existing copyright notices. When adding or updating bundled code, check that its license is GPL-compatible and update `THIRD_PARTY_LICENSES.txt`.
