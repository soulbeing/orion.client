# Building Orion for Apple Silicon

The Electron runtime used by Orion supports Apple Silicon, but an Apple Silicon
release must package both the arm64 Electron runtime and arm64 copies of native
Node modules (most importantly `nodegit`). An Intel (`x64`) DMG cannot be turned
into a native Apple Silicon build merely by renaming it.

## Recommended build host

Use an Apple Silicon Mac with:

- macOS and Xcode Command Line Tools;
- Node.js 14.17.5 (the version required by the existing release script);
- `jq`; and
- the usual signing environment (`CSC_LINK` and `CSC_KEY_PASSWORD`) if the DMG
  is intended for distribution.

From `modules/orionode/build`, run:

```sh
BUILD_MAC_ARM64=true ./electron_build.sh
```

The command optimizes the Orion client, rebuilds native modules for Electron,
and runs the pinned `electron-builder` tool with `--arm64`. The DMG and ZIP are
written below `modules/orionode/dist`.

## Cross-building

Cross-building on an Intel Mac or Linux also requires an arm64 `nodegit.node`.
Place that binary at:

```text
$NODEGIT_DIR/v0.27.0/electron/v16.0.7/mac-arm64/nodegit.node
```

Then set `NODEGIT_DIR` and `BUILD_MAC_ARM64=true` when invoking the build
script. The script stops rather than silently putting an Intel native module in
an Apple Silicon package when that binary is unavailable.

## Verifying the result

On macOS, verify the executable architecture before distributing the package:

```sh
file dist/mac-arm64/Orion.app/Contents/MacOS/Orion
lipo -archs dist/mac-arm64/Orion.app/Contents/MacOS/Orion
```

The output must contain `arm64`. For public distribution, sign and notarize the
application with an Apple Developer ID after confirming the architecture.
