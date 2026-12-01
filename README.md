# webrtc-build

Build scripts from webrtc-sdk/webrtc-build, adapted to package [vizoss/webrtc](https://github.com/vizoss/webrtc) for Android and Apple.

## Outputs

| Target | Host | Output |
|---|---|---|
| `apple` | macOS | `WebRTC.xcframework.zip` |
| `apple_prefixed` | macOS | `LiveKitWebRTC.xcframework.zip` |
| `apple_prefixed_stripped` | macOS | `LiveKitWebRTC-stripped.xcframework.zip` |
| `android` | Linux | `libwebrtc.aar` |
| `android_prefixed` | Linux | `libwebrtc_prefixed.aar` |
| `android_prefixed_stripped` | Linux | `libwebrtc_prefixed_stripped.aar` |
| `libwebrtc_linux_{x64,arm64}` | Linux | `libwebrtc-linux-<arch>-<config>.zip` |
| `libwebrtc_win_{x64,arm64}` | Windows | `libwebrtc-win-<arch>-<config>.zip` |

Every output is written to `_package/` with a `<name>.shasum` file next to it (`shasum -a 256` format).

## Building

```sh
# All targets passed together share one checkout and one gclient sync.
python3 scripts/build.py build apple apple_prefixed apple_prefixed_stripped
python3 scripts/build.py build android android_prefixed android_prefixed_stripped

# libwebrtc wrapper builds need a webrtc-sdk/libwebrtc checkout.
python3 scripts/build.py build libwebrtc_linux_x64 --libwebrtc-dir ../libwebrtc

# Build and run rtc_unittests (debug) for the host platform.
python3 scripts/build.py test
```

Options:

- `--commit <sha|tag|HEAD>`: the webrtc commit to build. Defaults to `WEBRTC_COMMIT` in [VERSION](VERSION).
- `--debug`: debug build.
- `--no-sync`: rebuild the existing checkout without fetching (local iteration).
- `--work-dir <dir>`: where `_source/` and `_package/` go (the default is the repository root).
- `--jobs <n>`: ninja parallelism.
- `--keep-out`: keep build outputs and the patched tree for incremental local builds. By default every build output under `src/out` is deleted once copied to `_package`, and the tree is reset on exit, so cached checkouts only hold sources.
- `--fresh`: delete the checkout and sync from scratch.
- `--sync-for <targets>`: also sync the dependencies of these targets (keeps shared caches identical across jobs).

Set `GIT_CACHE_PATH` to reuse a gclient git cache across runs.

Test resources (`src/resources`, large raw audio/video downloaded from Google Storage) are only needed by `test`, which downloads and verifies them on every run. They are removed together with build outputs, so source caches never contain them.

Patches applied per target live in [scripts/patches](scripts/patches).

## Mobile builds and releases

Push to `150.7871.09_vizoss` to build the source SHA in `VERSION`. The build
uploads `packages-android` (four ABIs) and `packages-apple` (XCFramework),
each with a SHA-256 checksum. Local build targets are listed above.

After the build succeeds, tag the same build-repository commit with its
`WEBRTC_BUILD_VERSION` and push the tag. Publishing downloads the successful
build's artifacts, verifies both checksums, and publishes to:

- Android Maven branch `maven-repo`, coordinate `io.github.vizoss:webrtc-android:<version>`.
- GitHub Releases in `vizoss/webrtc-build`, asset `WebRTC.xcframework.zip`, consumed by `WebRTC-SDK.podspec`.

Keep the Podspec version in sync with `WEBRTC_BUILD_VERSION`.
